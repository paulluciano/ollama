# ollama

Some pages:
- https://www.server-world.info/en/note?os=Debian_12&p=ollama&f=1
- https://thenewstack.io/connect-to-a-local-ollama-ai-instance-from-within-your-lan/
- https://msty.ai/
- https://www.mykolaaleksandrov.dev/posts/2025/07/ollama-network-setup/


Important Security Notes

    No Authentication: Ollama has no built-in auth—anyone with network access can use your models
    Firewall Scope: Restrict to Private network profile only
    IP Restrictions: Consider limiting access to specific client IPs
    VPN Access: For remote access, use VPN rather than exposing to internet
    Resource Monitoring: Monitor CPU/GPU usage to prevent resource exhaustion


Server Management

# Check service status
ollama ps

# Stop all running models  
ollama stop

# Remove a model
ollama rm llama3:8b

# Show model information
ollama show llama3:8b

Client Commands

# List available models on server
ollama list

# Pull model to server
ollama pull codellama:7b

# Run interactive session
ollama run codellama:7b

