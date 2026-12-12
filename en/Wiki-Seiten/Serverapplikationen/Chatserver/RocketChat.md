---
title: RocketChat
description: Chat server
published: true
date: 2026-01-23T11:29:04.391Z
tags: docker, docker compose
editor: markdown
dateCreated: 2026-01-23T11:27:39.887Z
---


# Overview - MongoDB Update

When updating MongoDB in Docker – for example from version **6.0** to **7.0** – the following steps are required:

1. Adjust Docker configuration (bump image version)  
2. Restart container  
3. Enter the container  
4. Start `mongosh`  
5. Read current FCV  
6. Set FCV  
7. Check again

## Detailed Steps

### 1. Adjust Docker configuration

Bump the MongoDB version used in your `docker-compose.yml` or Docker setup, e.g.:

```yaml
image: mongo:7.0
```

### 2. Restart container

```bash
docker-compose down
docker-compose up -d
```

### 3. Connect to the running container

```bash
docker exec -it <containername> bash
```

### 4. Start `mongosh`

```bash
mongosh
```

### 5. Read current Feature Compatibility Version

```javascript
db.adminCommand({ getParameter: 1, featureCompatibilityVersion: 1 })
```

### 6. Set Feature Compatibility Version

> Replace `7.0` with the target version matching your MongoDB update.

```javascript
db.adminCommand({ setFeatureCompatibilityVersion: "7.0" })
```

### 7. Check again

```javascript
db.adminCommand({ getParameter: 1, featureCompatibilityVersion: 1 })
```

## Reference

Official documentation for `setFeatureCompatibilityVersion`:  
https://www.mongodb.com/docs/manual/reference/command/setFeatureCompatibilityVersion/
