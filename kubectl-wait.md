 ```bash
 wait_time="$1"
  sleep_time="$2"
  thing="$3"
  condition="$4"

  while [[ "$wait_time" -gt 0 ]]; do

    if [[ "True"  == $(kubectl get $thing -o json | jq --arg match ${condition} -r '.status.conditions[] | select(.type==$match).status') ]]
    then
      echo "contition met"
      exit 0
    else
      echo "waiting for deployment"
      sleep "$sleep_time"
      wait_time=$((wait_time-sleep_time))
    fi
  done

  echo "wait for deployment $3 failed"
 exit 1
```