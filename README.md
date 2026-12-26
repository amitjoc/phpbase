# PHPBase

A modern Core PHP & Composer boilerplate with PSR-4 autoloading, automated testing, static analysis, and GitHub Actions CI/CD.

> **Status:** In active setup toward `v0.1.0 - Core Setup`. Composer, code quality tooling, and CI/CD workflows are being added incrementally through GitHub Milestones and Scrum sprints.

## Table of Contents

- [PHPBase](#phpbase)
  - [Table of Contents](#table-of-contents)
  - [Folder Structure](#folder-structure)
  - [Files Details](#files-details)
  - [Dev Dependencies](#dev-dependencies)
  - [Ides's](#idess)
  - [Reference](#reference)
    - [Conventional commit](#conventional-commit)
    - [Change Log](#change-log)

## Folder Structure

```text
phpbase/
├── bin              # Binary files for commands 
├── config/          # Application and environment configuration files
├── docs/            # Architecture notes and project documentation
├── logs/            # Runtime log directory (log files ignored by Git)
├── public/          # Web server document root
├── resources        # Public resoucres like css,images and js 
├── src/
│   └── Model/       # PSR-4 application source code
├── temps            # files which are not log or part of code but temprory in nature
├── tests/           # Automated test suite
├── vendors          # not included as it will be created during first composer.json run 
├── .editorconfig    # Consistent editor formatting rules
├── .env.example     # example environement file 
├── .gitattributes   # Line-ending normalization and archive export rules
├── .gitignore       # Untracked local, vendor, IDE, and cache files
├── .htaccess        # core htaccess file 
├── LICENSE          # MIT License
├── README.md        # Project documentation
└── composer.json    # Composer metadata, dependencies, and autoloading
```

## Files Details 

```
.editorconfig — Standardizes indentation, UTF-8 encoding, and LF line endings across editors.
.env.example -
.gitattributes — Normalizes line endings across OSes and excludes dev-only paths from release archives.
.gitignore — Excludes /vendor/, .env, IDE configs, OS artifacts, logs, and tool caches.
.htaccess  
LICENSE — MIT License.
README.md — readme document for project 
composer.json — Defines PHP version constraints, PSR-4 namespaces, dependencies, and scripts.

```
## Dev Dependencies  

| Dependency Name | Version | Remark |
|:----------------|:-------:|-------:|
| phpunit         |         |        |
| Monolog         |         |        |
| symfony console |         |        |

## Ides's 

1. Create different composer package for different functionality and integrate it with composer in Project  
    like `router`, `bootstrap`


## Reference

### Conventional commit
[Conventional commit](https://www.conventionalcommits.org/en/v1.0.0/)  
[GitHub Conventional Commits Cheatsheet](https://gist.github.com/qoomon/5dfcdf8eec66a051ecd85625518cfd13)  

### Change Log

[Change Log Generator](https://github.com/conventional-changelog/conventional-changelog)