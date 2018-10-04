# Plasma distributed in-memory cache

Plasma cache is used for caching hot layers to improve registry performance. 

## Components:
* Plasma master:
    1. Store layers/manifests => client `push_blob` => Plasma
    2. Load layers/manifests ==> client `pull_blob` <= Plasma
    3. Evict layers/manifests ==> master `push_blob` => registry
    4. Prefetch layers/manifests ==> master `pull_blob` <= registry
* Plasma clients:
    1. worker_threads `store_blob` => Plasma
    2. worker_threads `load_blob`  <= Plasma
    3. worker_threads `evict_blob`  => registry 
    4. worker_threads `prefetch_blob` <= registry
* New cache replacement and prefetch policy