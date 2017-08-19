# Environment setup

## Folder structure

* js -> backend-frontend shared code (scalajs )
* jvm -> backend code (play 2.5, scala 2.11)
* npm -> frontend code (typescript 2.4.2, react 15.6, webpack 3.4.1)

## Install basic dependencies

* [brew](https://brew.sh)
* Java 1.8+

```bash
    brew install java
```

* [Jenv](http://www.jenv.be/) - set Java 1.8 as default
* [Mamp](https://www.mamp.info/en/)
* Elasticsearch

```bash
    brew install elasticsearch
```

## Set up project

* Clone from git

```bash
    git clone https://github.com/stefanrmeier/play-scalajs-typescript-react-example.git
```

* Install scala dependencies

```bash
    cd PROJECT_DIR
    sbt/bin/sbt compile
```
* Run project

```bash
    cd PROJECT_DIR
    sbt/bin/sbt run
```

## Connect to the application

* Go to ```localhost:9000```

## Setup frontend development tools (optional)

* Install node

```bash
    brew install node
```

* Install npm tools

```bash
    npm install -g webpack
    npm install -g typescript
    ## For manual type definitions
    npm install -g typings
```

* Install project dependencies

```bash
    cd PROJECT_DIR/npm
    npm install
```

* Build project

```bash
    ## Prod build
    npm run build
    ## Dev build
    npm run build:dev
```

## Editors & Tools (Optional)

* [Sourcetree](https://www.sourcetreeapp.com/)
* [IntelliJ](https://www.jetbrains.com/idea/#chooseYourEdition)
* Open IntelliJ, add new sbt project and install Scala plugin

* [Visual Studio code](https://code.visualstudio.com/)
* [Markdown plugins](https://code.visualstudio.com/docs/languages/markdown)
* [Material theme](https://binaryify.github.io/Material-Theme-vscode/#/?id=about)