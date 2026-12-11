#!/usr/bin/env bash
# /usr/local/bin/ls-capture.sh
D=/var/tmp/ls-capture-$(date +%Y%m%d-%H%M%S); mkdir -p $D
API=localhost:9600
for i in 1 2 3; do
  curl -s "$API/_node/hot_threads?threads=15&human=true&ignore_idle_threads=true" > $D/hot_threads_$i.txt
  curl -s "$API/_node/stats/jvm" | jq '{heap: .jvm.mem.heap_used_percent, gc: .jvm.gc.collectors}' > $D/jvm_$i.json
  curl -s "$API/_node/stats/pipelines" | jq '.pipelines | to_entries[] | {pipeline: .key, flow: .value.flow, queue: .value.queue.events_count,
     plugins: [(.value.plugins.filters + .value.plugins.outputs)[] | {id, name, out: .events.out, ms: .events.duration_in_millis,
     ms_par_evt: (if (.events.out // 0) > 0 then (.events.duration_in_millis / .events.out) else null end)}] | sort_by(-.ms)}' > $D/pipelines_$i.json
  sleep 30
done
grep -iE "429|retry|retrying|timeout|rejected|circuit|OutOfMemory|bulk" /var/log/logstash/logstash-plain.log | tail -200 > $D/log_erreurs.txt
top -b -H -n1 -p $(systemctl show -p MainPID --value logstash) | head -40 > $D/threads_cpu.txt
echo "Capture dans $D"
