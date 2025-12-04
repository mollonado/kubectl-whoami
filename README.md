# kubectl-whoami

A simple kubectl plugin that displays your current Kubernetes identity, including username, groups, and context.

## What does it do?

This plugin uses the Kubernetes `SelfSubjectReview` API to retrieve your current authentication information. It displays:

- **Username** - Your authenticated username in the cluster
- **Groups** - All groups your identity belongs to
- **Current Context** - The kubectl context you're currently using

This is useful for:
- Verifying your authentication status
- Checking which groups you belong to for RBAC troubleshooting
- Confirming you're using the correct context
- Quick identity verification before running sensitive operations

## Prerequisites

- `kubectl` - Kubernetes command-line tool
- `jq` - Command-line JSON processor
- Access to a Kubernetes cluster

## Installation

### Install as kubectl plugin (via krew)

```bash
kubectl krew install mollonado/whoami
```

### Manual Installation

```bash
# Download the script
curl -sSL https://raw.githubusercontent.com/mollonado/kubectl-whoami/main/kubectl-whoami -o kubectl-whoami

# Make it executable
chmod +x kubectl-whoami

# Move to your PATH (choose one)
sudo mv kubectl-whoami /usr/local/bin/
# OR copy to krew bin directory
mv kubectl-whoami ~/.krew/bin/
```

## Usage

```bash
kubectl whoami
```

### Example Output

```
Kubernetes Identity:
Username: user@example.com

Groups:
  • system:authenticated
  • developers
  • cluster-admins

Current Context:
production-cluster
```

## How it Works

The plugin makes a `SelfSubjectReview` API call to the Kubernetes API server, which returns information about the authenticated user making the request. This works with any authentication method (certificates, tokens, OIDC, etc.) and requires no special permissions beyond being able to authenticate to the cluster.

## License

MIT

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.
