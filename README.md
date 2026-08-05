# mincni

mincni will be a minimal CNI plugin, written to understand what my CNI is actually doing before the parts I already use sit on top of it. When the kubelet hands it an empty network namespace, it will create a veth pair, move one end into the namespace as eth0 with an address and a default route, and attach the other end to a bridge on the host.

It is deliberately single-node. Cross-node routing, network policy and service load balancing are out of scope.

Done when a kind cluster created with no CNI comes up entirely on mincni and two pods on the node can reach each other by IP.
