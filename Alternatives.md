# Alternatives

**Feel free to complete, correct the list**

## Description

### Generic

- [`Cookiecutter`](https://cookiecutter.readthedocs.io/), lot of templates, require python + pip + install dependencies on system (automatic)
- [`Cookiecutter` — Similar projects](https://cookiecutter.readthedocs.io/en/latest/readme.html#similar-projects)
- [`sethyuan/fgen`](https://github.com/sethyuan/fgen): A file generator library to be used to generate project structures, file templates and/or snippets. Templates are based on mustache. require nodejs
- [project_init](https://crates.io/crates/project_init) in rust, use mustache for templating but I have some issues with it (project template creation not obvious, github only) I could contributes but I have incompatible requirements.
- [`skeleton`](https://crates.io/crates/skeleton), good idea but no template file, more like a script.
- [`porteurbars`](https://crates.io/crates/porteurbars), very similar but I discovered it too late.
- [`stamp`: A command line tool for creating one or more files from templates, written in Rust.](https://github.com/JakeStanger/stamp), created after ffizer
- [`cargo-scaffold`: cargo scaffold lets you scaffold and generate projects described in a simple TOML file](https://github.com/iomentum/cargo-scaffold), created after ffizer

### Specialized

specialized to a platform, build tool,...

- [The web's scaffolding tool for modern webapps | Yeoman](http://yeoman.io/), nodejs ecosystem
- [JHipster - Generate your Spring Boot + Angular/React applications!](https://www.jhipster.tech/) require java, dedicated to java web ecosystem, optionnated template (not generic)
- [`Giter8`](http://www.foundweekends.org/giter8/) require java + [Conscript](http://www.foundweekends.org/conscript/index.html)
- [`Typesafe activator`](https://developer.lightbend.com/start/), require java, target Scala ecosystem
- [`Maven – Archetypes`](https://maven.apache.org/guides/introduction/introduction-to-archetypes.html) require java + maven, target maven ecosystem
- [cargo-generate](https://github.com/ashleygwilliams/cargo-generate), limited capabilities, target rust/cargo ecosystem
- [mlf-core](https://mlf-core.readthedocs.io/en/latest/index.html) to create (and to update/sync) mlflow project

## Features Comparison

*TODO*

| Features  | ffizer | Cookiecutter | porteurbars | Comments |
| --------- | :----: | :----------: | :---------: | :------: |
| feature A |   ✅    |              |             |          |

