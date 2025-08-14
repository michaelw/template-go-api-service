# Copier Templates for Go API Services

A collection of Copier templates for rapid project scaffolding and standardized development workflows.

## Overview

This repository contains reusable [Copier](https://copier.readthedocs.io/) templates that help teams quickly bootstrap new projects with consistent structure, dependencies, and best practices.

## Prerequisites

Before using these templates, ensure you have:

1. **Copier** installed:

   On macOS:

   ```bash
   brew install copier
   ```

2. **Docker** (for containerized development)

## Usage

### Quick Start

To generate a new project from a template:

```bash
# Using copier (supports template updates)
copier copy --trust https://github.com/michaelw/template-go-api-service hello-world-api
```

You'll be prompted for the following information:

```
🎤 Project slug
   hello-world-api
🎤 API resource name in CamelCase
   HelloWorld
🎤 Human-readable project name
   HelloWorld API Service
🎤 Go module path
   github.com/user/hello-world-api
🎤 Short description of the service
   Short description of the service
```

This will generate a project structure like:

```
hello-world-api/
├── README.md
├── go.mod
├── go.sum
├── Dockerfile
├── docker-compose.yaml
├── docker-compose.dev.override.yaml
├── .air.toml
├── cmd/
│   └── hello-world-service/
│       └── main.go
├── internal/
│   └── server/
│       ├── handlers.go
│       ├── openapi.go
│       ├── types.go
│       └── util.go
├── api/
│   ├── openapi.yaml
│   ├── generate.go
│   ├── server.cfg.yaml
│   └── types.cfg.yaml
├── docs/
│   └── copilot-instructions.md
└── scripts/
    └── docker-entrypoint.sh
```

### Template Variables

#### Go API Service Template

| Variable | Description | Example |
|----------|-------------|---------|
| `project_slug` | Project directory and module name | `hello-world-api` |
| `api_resource` | Main resource/handler name (auto-generated) | `HelloWorld` |
| `project_name` | Human-readable project name | `HelloWorld API Service` |
| `go_module` | Go module path | `github.com/user/hello-world-api` |
| `project_description` | Brief description of the service | `REST API for hello world operations` |

## Development Workflow

After generating a project:

1. **Navigate to the project directory**:
   ```bash
   cd your-new-project
   ```

2. **Initialize git repository** (if not already done):
   ```bash
   git init
   git add .
   git commit -m "Initial commit from template"
   ```

3. **Start development environment**:

   With K8s:

   ```bash
   devspace dev          # or:
   devspace dev --vscode # (do not choose "Open in DevContainer" in VSCode again, this is already done)

   curl localhost:3000/health
   ```

   With docker-compose:

   ```bash
   docker compose up --build
   ```

4. **Building the project**:
   ```bash
   devspace run generate
   devspace run compile # automatic when using air
   ```

   Edits are automatically compiled, with the exception of generated code.  For that,
   re-run `devspace run generate`.

5. **Keep project up to date** (using copier):

   ```bash
   # Check for updates and apply them
   copier update --trust --skip-answered
   ```

## Using Copier for Template Management

[Copier](https://copier.readthedocs.io/) is a library and CLI tool for rendering project templates with advanced features like project updates, migrations, and extensible templating.

### Why Use Copier?

- **Template Updates**: Built-in support for updating projects when templates change
- **Jinja2 Templating**: Full power of Jinja2 templating engine
- **Migration Support**: Handle complex updates with custom migration scripts
- **Git Integration**: Automatic git initialization and commit tracking
- **Type Safety**: Validate user inputs with type checking
- **Conditional Logic**: Complex conditional rendering based on user choices

### Copier Workflow

#### 1. Creating a New Project

```bash
# Create a new project using copier
copier copy https://github.com/michaelw/template-go-api-service my-new-api

# You can also specify template version
copier copy https://github.com/michaelw/template-go-api-service --ref v1.0.0 my-new-api
```

#### 2. Updating Your Project

```bash
# Update your project with the latest template changes
copier update

# Update to a specific template version/commit
copier update --ref v1.0.0

# Show what would change without applying updates
copier update --dry-run
```

#### 3. Reconfiguring Your Project

```bash
# Change template configuration and regenerate
copier recopy

# Recopy with different answers
copier recopy --answers-file .copier-answers.yml
```

#### 4. Handling Update Conflicts

When updating, you may encounter conflicts between template changes and your customizations:

```bash
# If conflicts occur during update, resolve them manually
copier update

# Copier will show you the conflicting files
# After resolving conflicts, commit them
git add .
git commit -m "Resolve template update conflicts"
```

### Copier Configuration

Copier stores its configuration in `.copier-answers.yml` in your project root:

```yaml
# Changes here will be overwritten by Copier. NEVER EDIT MANUALLY.
# See https://copier.readthedocs.io/ for docs about updating or re-generating.
_commit: abc123def456
_src_path: https://github.com/michaelw/template-go-api-service
api_resource: HelloWorld
go_module: github.com/user/hello-world-api
project_description: REST API for hello world operations
project_name: HelloWorld API Service
project_slug: hello-world-api
```

### Best Practices with Copier

1. **Regular Updates**: Check for template updates regularly (weekly/monthly)
2. **Small, Frequent Updates**: Update incrementally rather than waiting for major changes
3. **Test After Updates**: Always test your application after template updates
4. **Commit Before Updating**: Ensure your project is in a clean git state before updating
5. **Review Changes**: Use `--dry-run` to understand what will change before updating

### Example Update Workflow

```bash
# 1. Ensure your project is in a clean state
git status
git add .
git commit -m "Save current work before template update"

# 2. Preview what will change
copier update --dry-run

# 3. Apply the updates
copier update

# 4. Review and test the changes
git diff
# Test your application...

# 5. Commit the template updates
git add .
git commit -m "Update from template: add new logging configuration"
```

### Troubleshooting Copier Updates

#### Common Issues:

1. **Merge Conflicts**:
   ```bash
   # Manually resolve conflicts in your editor, then:
   git add .
   git commit -m "Resolve template update conflicts"
   ```

2. **Reset to Template State**:
   ```bash
   # If you want to regenerate with new answers
   copier recopy --force
   ```

3. **Update Configuration**:
   ```bash
   # Change your answers and regenerate
   copier recopy
   ```

## Contributing

### Adding New Templates

1. Create a new directory in the repository root
2. Include a `copier.yaml` file with template variables and configuration
3. Structure your template using `{{variable_name}}` syntax
4. Add `.jinja` suffix to files containing templating expressions
5. Update this README with documentation for the new template

### Template Best Practices

- Use descriptive variable names in `copier.yaml`
- Provide sensible defaults for all variables
- Use type validation and help text for user inputs
- Include comprehensive documentation in generated projects
- Follow language-specific conventions and project structures
- Include development tooling (Docker, scripts, etc.)
- Add proper error handling and logging
- Use Jinja2 conditionals for optional features

---
**Happy Copier-ing!** 🚀
