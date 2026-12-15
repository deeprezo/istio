###################kiali-cross-ns-test

kubectl apply -f kiali-cross-ns-test.yaml
kubectl -n demo-client rollout status deploy/client --timeout=300s
kubectl -n demo-server rollout status deploy/helloworld --timeout=300s
kubectl get pods -n demo-client -n demo-server   # expect 2/2 on both (app + sidecar)

What it creates (manifests/kiali-cross-ns-test.yaml):
- demo-client/client — loops curl http://helloworld.demo-server.svc.cluster.local:5000/hello every 3s (traffic generates itself, no exec needed)
- demo-server/helloworld — helloworld v1 on :5000
- Both namespaces pre-labelled istio-injection=enabled, pods carry version: v1 labels (so no Missing Version warning this time)

Verify traffic before opening Kiali:
kubectl -n demo-client logs deploy/client | head
# expect repeated: Hello version: v1, instance: helloworld-...

Then in Kiali (http://localhost:20001/kiali):
1. Left nav → Graph
2. Top namespace selector → select both demo-client and demo-server (single-namespace view hides the cross-namespace edge)
3. Duration → Last 5 minutes (or 1m), Graph Type → Versioned app
4. Wait ~30–60s for Prometheus scrape + Kiali's 1m graph cache, then refresh

You should see a green edge client (demo-client) → helloworld (demo-server) at ~0.33 rps with HTTP 200. Click the edge/node for response-code and latency detail.

Cleanup anytime: kubectl delete -f kiali-cross-ns-test.yaml

Note: your existing kali-tools → default/helloworld pair is already cross-namespace too (and kali recovered to 2/2 after your inotify raise) — this dedicated pair is just cleaner since it traffic-generates on its own.
###########################
