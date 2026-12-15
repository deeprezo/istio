#kiali-cross-ns-test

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

#kiali-external-test.yaml

kubectl apply -f /home/deeprezo/kind-istio/manifests/kiali-external-test.yaml
kubectl -n demo-server get gw,vs
istioctl analyze -n demo-server

It adds, in demo-server: a Gateway (ingressgateway, port 80, hosts: ["*"]) + VirtualService (hosts: ["*"], /hello → helloworld:5000). Wildcard is fine here — gateway-only, not mesh.

Test from outside the cluster (kind doesn't map 80 to your host, so forward the real ingressgateway to a free host port — :18080 is free):

# Terminal A — outside entry point
kubectl -n istio-system port-forward svc/istio-ingressgateway 18080:80

# Terminal B — act as an external client
curl -si http://127.0.0.1:18080/hello | head -20
for i in $(seq 1 20); do curl -s http://127.0.0.1:18080/hello; echo; done
# expect: Hello version: v1 ... (all 20 — demo-server has only v1)
curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:18080/wrong   # expect 404

For a persistent graph edge (like the in-cluster client), run instead in Terminal B:
while true; do curl -s http://127.0.0.1:18080/hello; echo; sleep 3; done

Wait ~30s for Prometheus scrape, then Kiali (http://localhost:20001/kiali → Graph) with namespaces istio-system + demo-server selected, duration 5m — you should see istio-ingressgateway → helloworld v1 (demo-server), distinct from the internal demo-client → demo-server edge.

Cleanup: kubectl delete -f /home/deeprezo/kind-istio/manifests/kiali-external-test.yaml
