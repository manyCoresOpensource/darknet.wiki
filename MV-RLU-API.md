# MV-RLU?
### 기존 Read/Write lock
- read 도중 read 발생 : no block (몇 놈이 동시에 읽든 상관없음)
- write 도중 read 발생 : blocked
- read 도중 write 발생 : blocked
- write 도중 write 발생 : blocked 

### MV-RLU
- read 도중 read 발생 : no block  
- write 도중 read 발생 : no block (read 발생 시점 기준, 가장 최근 commit clock을 가진 노드 값 read)  
- read 도중 write 발생 : blocked 
- write 도중 write 발생 : blocked (하나만 가능. critical section)  

ref (Read/Write lock) : https://ozt88.tistory.com/36, https://kukuta.tistory.com/35  
ref (MV-RLU) : https://www.youtube.com/watch?v=nyIIvBR6REg&feature=emb_title
# API Description
### Initialize / Deinitialize
* for MV-RLU framework  
`int RLU_INIT()` ---- return : 정상 성공시 0   
`void RLU_FINISH()`  

* for POSIX thread  
`mvrlu_thread_struct_t *RLU_THREAD_ALLOC()`  
  self = RLU_THREAD_ALLOC()  
`void RLU_THREAD_INIT(self)`  
`void RLU_THREAD_FINISH(self)`  
`void RLU_THREAD_FREE(self)`  

### Lock Functions
`void RLU_READER_LOCK(self)` ---- phread_rwlock_rdlock()  
`void RLU_READER_UNLOCK(self)` ---- pthread_rwlock_unlock()  
`int RLU_TRY_LOCK(self, p)` ---- pthread_rwlock_trywrlock()  
`void RLU_ABORT(self)` ---- RLU_TRY_LOCK 과 연달아 쓰임    

### Pointer operations
`void RLU_ALLOC(size)` ---- malloc(size)   
`void RLU_FREE(self, p)` ---- free(p)  
`void RLU_ASSIGN_PTR(self, p, q)` ---- p = q  
`int RLU_IS_SAME_PTRS(p, q)` ---- p == q  
`void RLU_DEREF(self, p)` ---- *p  

### Etc
`int RLU_TRY_LOCK_CONST(self, p)`  
`void RLU_PRINT_STATS()` ---- MV-RLU 통계 출력 

source : mv-rlu/include/mvrlu.h  
source : mv-rlu/lib/mvrlu.c

# How to use
1. RLU_INIT()
2. 기존 포인터 연산은 모두 RLU 함수 사용

5. RLU_FINISH()

### Example
    // mv-rlu/benchmark/rlu/hash-list.c
    int rlu_list_add(rlu_thread_data_t *self, list_t *p_list, val_t val) {
            int result;
            node_t *p_prev, *p_next;
            val_t v;

    restart:
            RLU_READER_LOCK(self);

            p_prev = (node_t *)RLU_DEREF(self, (p_list->p_head));
            p_next = (node_t *)RLU_DEREF(self, (p_prev->p_next));

            if (p_prev == NULL || p_next == NULL) {
                    perror("NULL from RLU_DEREF");
                    exit(1);
            }

            while (1) {
                    //p_node = (node_t *)RLU_DEREF(self, p_next);
                    v = p_next->val;

                    if (v >= val) {
                            break;
                    }

                    p_prev = p_next;
                    p_next = (node_t *)RLU_DEREF(self, (p_prev->p_next));
            }

            result = (v != val);

            if (result) {
                    if (!RLU_TRY_LOCK(self, &p_prev)) {
                            RLU_ABORT(self);
                            goto restart;
                    }
                    if (!RLU_TRY_LOCK(self, &p_next)) {
                            RLU_ABORT(self);
                            goto restart;
                    }

                    node_t *p_new_node = rlu_new_node();
                    p_new_node->val = val;

                    RLU_ASSIGN_PTR(self, &(p_new_node->p_next), p_next);
                    RLU_ASSIGN_PTR(self, &(p_prev->p_next), p_new_node);
            }

            RLU_READER_UNLOCK(self);

            return result;
    }
