# Code structure

Here is an overview of the project structure:
```
├── documentation
│   └── ...
├── modules
│   ├── characters
│   │   ├── Characters.fs
│   │   └── characters.fsproj
│   ├── characters.test
│   │   ├── CharactersTest.fs
│   │   └── characters.test.fsproj
│   ├── dice
│   │   ├── Dice.fs
│   │   └── dice.fsproj
│   └── dice.test
│       ├── DiceTest.fs
│       └── dice.test.fsproj
├── resources
│   ├── logo.png
│   └── ...
├── dorc.sln
├── LICENSE
└── README.md
```

## Important directories
* **Modules:** This folder contains the different module projects (and their corresponding test projects, suffixed with ".test").