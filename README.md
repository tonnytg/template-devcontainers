# Dev Containers

To maintain Host clean without libs and risks, best practices it is run only libs inside Containers like WSL.

# Helpers

Clone and create folder `.devcontainer`
Create files `devcontainer.json`
Create file `Dockerfile`


# Examples of devcontainer.json

```
// For format details, see https://aka.ms/devcontainer.json. For config options, see the
// README at: https://github.com/devcontainers/templates/tree/main/src/ubuntu
{
	"name": "Ubuntu Dev",
	// Or use a Dockerfile or Docker Compose file. More info: https://containers.dev/guide/dockerfile
	// "image": "mcr.microsoft.com/devcontainers/base:noble",

	// Uncomment the next line to use a Dockerfile to build the container.
	"build": {
    	"dockerfile": "Dockerfile"
  	},
	// Set *default* container specific settings.json values on container create.
	"customizations": {
		"vscode": {
		"settings": {
			"terminal.integrated.shell.linux": "/bin/bash"
		},
		// Add the IDs of extensions you want installed when the container is created.
		"extensions": []
		}
	},
	// Use 'postCreateCommand' to run commands after the container is created.
	"postCreateCommand": "go version && node -v && npm -v && python3 --version && terraform --version && aws --version && kubectl version --client",

	// Features to add to the dev container. More info: https://containers.dev/features.
	// "features": {},

	// Use 'forwardPorts' to make a list of ports inside the container available locally.
	// "forwardPorts": [3000]


	// Use 'postCreateCommand' to run commands after the container is created.
	// "postCreateCommand": "uname -a",

	// Configure tool-specific properties.
	// "customizations": {},

	// Uncomment to connect as root instead. More info: https://aka.ms/dev-containers-non-root.
	// "remoteUser": "root"
}
```
