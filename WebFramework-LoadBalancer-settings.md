WebFramework LoadBalancer uses this list of settings:

in WebFrameworkLoadBalancer section:
1. loadBalancerIp(default: 0.0.0.0)
2. loadBalancerPort(default: 80)
3. loadBalancerTimeout(default: 0) // wait for connection (0 means infinite wait)
4. listOfServers // map of connection data to all servers

# Example
```yaml
{
  "WebFrameworkLoadBalancer": {
    "loadBalancerIp": "0.0.0.0",
    "loadBalancerPort": "80",
    "loadBalancerTimeout": 0,
    "listOfServers": {
      "127.0.0.1": [
        "8500"
      ],
      "192.168.0.4": [
        "8501"
      ]
    }
  }
}
```