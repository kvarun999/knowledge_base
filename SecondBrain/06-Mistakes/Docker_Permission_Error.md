---
tags: [mistake]
---
# Mistake: Docker Socket Permissions

### Goal
To run docker commands without using sudo.

### Problem
Received "permission denied" when connecting to the Docker daemon socket.

### Fix
Added the user to the 'docker' group using: sudo usermod -aG docker $USER.

Links: [[Learning_Note]], [[Dashboard]]
