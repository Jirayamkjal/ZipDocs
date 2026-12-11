# ZipDocs
GET _cat/thread_pool/write?v&h=node_name,active,queue,rejected,completed
GET _nodes/stats/indices/indexing?filter_path=nodes.*.name,nodes.*.indices.indexing.index_time_in_millis,nodes.*.indices.indexing.index_current
GET _cluster/health
