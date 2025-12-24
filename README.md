# WordPress CI/CD Pipeline

This repository is set up with a GitHub Actions workflow for automated linting and deployment.

## CI/CD Pipeline Workflow

The pipeline consists of two main jobs:
1. **Lint PHP**: Checks for PHP syntax errors in your themes and plugins (skipping core files).
2. **Deploy**: Automatically syncs your files to your hosting provider via FTP/SFTP when you push to the `main` branch.

## Setup Instructions

### 1. GitHub Secrets
To enable deployment, you must add the following secrets to your GitHub repository (`Settings > Secrets and variables > Actions`):

| Secret Name | Description |
| ----------- | ----------- |
| `FTP_SERVER` | Your FTP/SFTP server address (e.g., `ftp.example.com`) |
| `FTP_USERNAME` | Your FTP/SFTP username |
| `FTP_PASSWORD` | Your FTP/SFTP password |

### 2. Configure Deployment Path
If your WordPress installation is in a specific folder (like `public_html`), update the `server-dir` in `.github/workflows/main.yml`.

### 3. Exclude Files
The workflow is configured to exclude `wp-config.php` and `.htaccess` to avoid overwriting server-specific configurations. You can manage exclusions in the workflow file.

## Local Development
- Run your local environment using XAMPP.
- Use Git to track changes and push to GitHub.
