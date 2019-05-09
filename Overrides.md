## Following are the files that are added to avoid extensive changes in core.

### Makefile.philu

This file is the replica of “Makefile” all we did is to remove the additional command which we don’t need for basic setup. We only need “dev.clone”, “dev.provision.run”, “dev.provision” and “check-memory” commands for that. Following are the changes in this file.
```
dev.clone: ## Clone service repos to the parent directory
./repo.sh clone_philu

dev.provision.run: ## Provision all services with local mounted directories
DOCKER_COMPOSE_FILES="-f docker-compose.yml -f docker-compose-host.yml" $(WINPTY) bash ./provision_philu.sh
```

### Provision_philu.sh
This file is the exact replica of “proviision.sh”. I just remove provisions for those services which we don’t require. 
