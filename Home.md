# KQL Template Repository

<div align="center">
  <img src="assets/images/logo.png" alt="KQL Template Repository Logo" width="150">
</div>

Welcome to the KQL Template Repository! This project provides a structured and efficient way to manage, execute, and organize Kusto Query Language (KQL) queries against Azure Log Analytics workspaces.

## Overview

This repository serves as a template for organizing and executing KQL queries with features like:

- **Structured Query Management**: Organize queries in logical folders
- **Flexible Output Formats**: JSON, Table, TSV, YAML, and more
- **Multiple Output Destinations**: Console display or file output
- **Advanced Transformations**: Filter results using JMESPath queries
- **Compression Options**: Optimize storage with GZIP or ZIP compression
- **Automation**: GitHub Actions workflow for scheduled query execution
- **Local Execution**: Run queries from your development environment

## Quick Start

1. **Create your repository** using this template
2. **Configure Azure** access for your queries
3. **Set up GitHub** secrets for authentication
4. **Execute queries** via GitHub Actions or locally
5. **Review results** in your preferred format

## Documentation

<div align="center">
  <table>
    <tr>
      <td align="center">
        <a href="Azure">
          <i class="fa fa-cloud" style="font-size: 2em; color: #0078D4;"></i>
          <br />Azure Setup
        </a>
      </td>
      <td align="center">
        <a href="GitHub">
          <i class="fab fa-github" style="font-size: 2em;"></i>
          <br />GitHub Setup
        </a>
      </td>
      <td align="center">
        <a href="Configuration">
          <i class="fa fa-cog" style="font-size: 2em;"></i>
          <br />Configuration
        </a>
      </td>
      <td align="center">
        <a href="Usage">
          <i class="fa fa-book" style="font-size: 2em;"></i>
          <br />Usage Guide
        </a>
      </td>
    </tr>
  </table>
</div>

## Example Configuration

```yaml
version: '1.0'

queries:
  - file: 'security-events.kql'
    output:
      - format: table  # Console output in table format
        query: >-
          [].{
            Time: TimeGenerated,
            Event: EventID,
            Computer: Computer,
            Account: Account
          }[:10]

      - format: json   # Complete data in JSON file
        file: 'query-results/security-events.json'
        compression: gzip
```

## Getting Help

If you encounter any issues or have questions about using this repository, please check:

- The detailed documentation linked above
- [GitHub Issues](https://github.com/christosgalano/kql-template-repo/issues)
- Contributing guidelines in the repository's [CONTRIBUTING.md]() file
