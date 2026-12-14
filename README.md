
urllib3.exceptions.ReadTimeoutError: HTTPSConnectionPool(host='es-vip.prod.local', port=9200): Read timed out. (read timeout=20)
ERROR:elastalert:Error writing alert info to Elasticsearch: ConnectionTimeout caused by - ReadTimeout(HTTPSConnectionPool(host='es-vip.prod.local', port=9200): Read timed out. (read timeout=20))
TimeoutError: The read operation timed out
     raise ReadTimeoutError(
 urllib3.exceptions.ReadTimeoutError: HTTPSConnectionPool(host='palp-elasticsearch-index.gestion.mrqgest', port=9200): Read timed out. (read timeout=20)
 ERROR:elastalert:Error running query: [{'shard': 0, 'index': 'rq-winlog.xml-production-2026-12-14', 'node': None, 'reason': {'type': 'no_shard_available_action_exception', 'reason': None}}]
TimeoutError: The read operation timed out
     raise ReadTimeoutError(
