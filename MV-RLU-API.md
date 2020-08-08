## Initialize / Deinitialize
### for MV-RLU framework
* RLU_INIT()
* RLU_FINISH()
### for POSIX thread
* self = RLU_THREAD_ALLOC()
* RLU_THREAD_INIT(self)
* RLU_THREAD_FINISH(self)
* RLU_THREAD_FREE(self)  


## Lock Functions
* RLU_READER_LOCK(self)
* RLU_TRY_LOCK(self, p)
* RLU_READER_UNLOCK(self)
* RLU_ABORT(self)  


## Pointer operations
* RLU_ALLOC(size)
* RLU_FREE(self, p)
* RLU_ASSIGN_PTR(self, &p, q)
* RLU_IS_SAME_PTRS(p, q)
* RLU_DEREF(self, p)