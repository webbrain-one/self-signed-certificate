

# Self-Signed Wildcard Certificates
This tool is used to issue wildcard certificates, making it convenient for debugging in development environments.

## Features
1. You can generate certificates for any number of websites. You only need to import the root certificate once, eliminating the need for repeated imports;
1. Reduces repetitive and unnecessary organization information input; you only need to enter the domain name when creating a certificate;
1. Wildcard certificates can simplify `nginx` configuration. For example, if you want to simulate a CDN:  
Suppose your project website is `example.dev`, and the CDN website is set to `cdn.example.dev`,  
You only need to configure one server block in `nginx`, listing both `example.dev`  
and `cdn.example.dev` in `server_name`. They can share the same `*.example.dev` certificate.
1. Now, with just one certificate, you can handle all your project websites!

Uses `SAN` to support multiple domains and wildcard domains:
```ini
subjectAltName=DNS:*.one.dev,DNS:one.dev,DNS:*.two.dev,DNS:two.dev,DNS:*.three.dev,DNS:three.dev
```

## System Requirements
1. Linux, `openssl`
1. Pre-configure your local development domains using `hosts` or `dnsmasq`,  
for example, pointing `example.dev` to `127.0.0.1`

## Usage
```bash
./gen.cert.sh <domain> [<domain2>] [<domain3>] [<domain4>] ...
```
Replace `<domain>` with your domain name, e.g., `example.dev`

The output will look like this:

![Output Screen](docs/output.png)

If you have multiple project websites, you can add them all, separated by spaces.

The generated certificates are located at:
```text
out/<domain>/<domain>.crt
out/<domain>/<domain>.bundle.crt
```

The certificate validity period is 2 years. You can modify `ca.cnf` to change this duration.

The root certificate is located at:  
`out/root.crt`  
After successful generation, import the root certificate into your operating system and trust it.

The root certificate validity period is 20 years. You can modify `gen.root.sh` to change this duration.

The certificate private key is located at:  
`out/cert.key.pem`

The `<domain>.bundle.crt` file contains the certificate concatenated with the CA chain, ready to be added to your `nginx` configuration.  
You can then happily access your local development websites using `https`.

## Cleanup
You can run `flush.sh` to clear all history, including the root certificate and website certificates.

## Configuration
You can modify `ca.cnf` to change the certificate validity period.
```ini
default_days    = 730
```

You can modify `gen.root.sh` to customize your root certificate name and organization.

You can also modify `gen.cert.sh` to customize the organization for your website certificates.

## References / Credits
https://github.com/Fishdrowned/ssl
