## Initialize / Deinitialize
#### for MV-RLU framework
`int RLU_INIT()` ---- return : 정상 성공시 0   
`void RLU_FINISH()`

#### for POSIX thread
`mvrlu_thread_struct_t *RLU_THREAD_ALLOC()`
  
self = RLU_THREAD_ALLOC()  
`void RLU_THREAD_INIT(self)`  
`void RLU_THREAD_FINISH(self)`  
`void RLU_THREAD_FREE(self)`  

## Lock Functions
`void RLU_READER_LOCK(self)` ---- phread_rwlock_rdlock()  
`void RLU_READER_UNLOCK(self)` ---- pthread_rwlock_unlock()  
`int RLU_TRY_LOCK(self, p)` ---- pthread_rwlock_trywrlock()  
`void RLU_ABORT(self)` ---- RLU_TRY_LOCK 과 연달아 쓰임    

## Pointer operations
`void RLU_ALLOC(size)` ---- malloc(size)   
`void RLU_FREE(self, p)` ---- free(p)  
`void RLU_ASSIGN_PTR(self, p, q)` ---- p = q  
`int RLU_IS_SAME_PTRS(p, q)` ---- p == q  
`void RLU_DEREF(self, p)` ---- *p  

## Etc
`int RLU_TRY_LOCK_CONST(self, p)`  
`void RLU_PRINT_STATS()` ---- MV-RLU 통계 출력 





source : mv-rlu/include/mvrlu.h  
source : mv-rlu/lib/mvrlu.c