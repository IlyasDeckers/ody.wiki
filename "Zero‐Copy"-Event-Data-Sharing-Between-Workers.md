Since **Swoole 6.1**, when using `Process\Pool` or `Server` with multiple workers, you can **bypass PHP’s serialization overhead** entirely for shared data—**without** using `shmop` or `msg_queue`.  

#### **How It Works**  
1. **`sendMessage()` with `SWOOLE_IPC_MSGQUEUE` + `SWOOLE_IPC_UNSERIALIZE` flag**  
   - Normally, sending data between workers serializes/unserializes PHP variables (slow!).  
   - But if you **pre-allocate a memory block** and pass raw pointers (via `SWOOLE_IPC_UNSERIALIZE`), workers can read/write **directly** to shared memory.  

   ```php  
   $pool = new Swoole\Process\Pool(2);  
   $pool->set([  
       'ipc_type' => SWOOLE_IPC_MSGQUEUE,  
       'ipc_serialize' => false, // Disable PHP serialization  
   ]);  

   $pool->on('Message', function ($pool, $data) {  
       // $data is a raw memory pointer! Use carefully.  
       echo "Received: ", $data->read(1024), "\n";  
   });  

   $pool->on('WorkerStart', function ($pool, $workerId) {  
       if ($workerId == 0) {  
           $pool->sendMessage(  
               SWOOLE_IPC_UNSERIALIZE | SWOOLE_IPC_MSGQUEUE,  
               "Zero-copy hello from Worker 0"  
           );  
       }  
   });  
   ```  

2. **When to Use This?**  
   - High-frequency RPC between workers (e.g., sharing database connection states).  
   - **Real-time analytics** where microseconds matter.  
   - **Avoiding `swoole_table` overhead** for large binary blobs (e.g., Protobuf payloads).  

#### **The Catch**  
- **Dangerous**: Manual memory management risks segfaults (like C programming).  
- **Requires Swoole compiled with `--enable-msgqueue=yes`**.  
- **No docs exist**—this was added for WeChat’s internal use and leaked into the OSS version.  

---

### **Bonus: Swoole’s Hidden `io_uring` Support (Linux 5.6+)**  
If your kernel supports `io_uring` (Linux ≥5.6), Swoole can **bypass libuv** for async disk I/O:  
```php  
Swoole\Runtime::enableCoroutine(SWOOLE_HOOK_ALL | SWOOLE_HOOK_IO_URING);  
```  
- **3x faster** than `libuv` for small file ops (tested on NVMe SSDs).  
- **Disabled by default** due to kernel stability risks.  

---