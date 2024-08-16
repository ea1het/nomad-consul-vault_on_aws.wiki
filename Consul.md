# Setup TLS

## Official docs
[Official Docs - TLS CA Setup](https://developer.hashicorp.com/consul/tutorials/archive/tls-encryption-secure?utm_source=docs&productSlug=consul&tutorialSlug=security&tutorialSlug=tls-encryption-secure)

## Process description
1. Create the CA and certificates _**before**_ starting Consul service:

    ```consul tls ca create```


2. Generate server certificates

    ```consul tls cert create -server -dc dc1```

    In order to authenticate Consul servers, servers are provided with a special certificate - one that contains server.dc1.consul in the Common Name and in the Subject Alternative Name. If you enable [verify_server_hostname](https://developer.hashicorp.com/consul/docs/agent/config/config-files#verify_server_hostname), only agents that provide such certificate are allowed to boot as a server. Without `verify_server_hostname = true` an attacker could compromise a Consul client agent and restart the agent as a server in order to get access to all the data in your datacenter! This is why server certificates are special, and only servers should have them provisioned.

3. Distribute the server certificates

    There are two methods for distributing client certificates: auto encryption and operator. We recommend the auto-encryption method to alleviate the client certificate generation and distribution step for operators. This method uses the Connect CA to generate client certificates, which are automatically distributed to all Consul clients.

    ### Consul server agent auto encrypt TLS configuration

    ```
    verify_incoming = true
    verify_outgoing = true
    verify_server_hostname = true
    ca_file = "consul-agent-ca.pem"
    cert_file = "dc1-server-consul-0.pem"
    key_file = "dc1-server-consul-0-key.pem"
    auto_encrypt {
      allow_tls = true
    }
    ``` 

    Notice that in addition to the verify settings, you need to enable `allow_tls`. The verify settings ensure that all communication between servers and clients is verified. When [auto_encrypt](https://developer.hashicorp.com/consul/docs/agent/config/config-files#allow_tls) is enabled, `verify_outgoing` is enabled by default.

    ### Consul client agent auto encrypt TLS configuration

    ```
    verify_incoming = false
    verify_outgoing = true
    verify_server_hostname = true
    ca_file = "consul-agent-ca.pem"
    auto_encrypt = {
      tls = true
    }
    ```
4. Start Consul again

    `systemctl start consul` 

