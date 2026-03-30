# @pamfilico/flask-cli-tools

Flask route analysis, usage reports, and comment management CLI tools.

## Installation

```bash
pip install git+https://github.com/pamfilico/flask-cli-tools.git
```

## Commands

### flask_route_usage_report

Analyze Flask routes and their frontend usage, generating markdown reports.

```bash
flask_route_usage_report --backend ./ --frontends ../frontend --api-path app/api/v1
```

### add_usage_comments

Add usage comments to Flask route files based on generated reports.

```bash
add_usage_comments --dry-run
add_usage_comments --backend-path ./
```

### remove_route_usage_comments

Remove all route usage comment blocks from backend files.

```bash
remove_route_usage_comments --dry-run
```

### update_route_usage_comments

Chain: remove old comments, generate fresh reports, add updated comments.

```bash
update_route_usage_comments
update_route_usage_comments --dry-run
```

## Configuration

All tools support `pyproject.toml` configuration:

```toml
[tool.flask_route_usage]
backend = "./"
api_path = "app/api/v1"
frontends = ["../frontend"]
frontend_src = "src"

[tool.add_usage_comments]
backend_path = "./"
```
