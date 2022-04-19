# Altair cloud sessions

The Altair supports single user sessions. The session enabled version of the Altair holds a connection for at least 30 minutes. If after 30 minutes, another user connects, your session will be closed. A new session reset the filesystem, memory, and the CPU.

## Docker container port requirements

You must forward external port 8082 to internal port 8082
