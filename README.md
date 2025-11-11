# HD Demos Assets

Shared asset storage for multiple demo projects.

## Structure

```
hd-demos-assets/
├── disney/
│   ├── characters/     # 353 character images
│   └── movies/         # 1,499 movie images
└── sierra/
    └── games/          # 63 game images
        ├── backgrounds/
        └── games/
```

## Azure Blob Storage

All assets are uploaded to Azure Blob Storage:

- **Account**: `hddemoassets`
- **Container**: `assets`
- **Public Access**: Read-only blob access

## Usage

### Disney Assets

```
https://hddemoassets.blob.core.windows.net/assets/disney/characters/<filename>
https://hddemoassets.blob.core.windows.net/assets/disney/movies/<filename>
```

### Sierra Assets

```
https://hddemoassets.blob.core.windows.net/assets/sierra/games/<path>/<filename>
```

## Statistics

- **Total Disney Assets**: 1,852 files
- **Total Sierra Assets**: 63 files
- **Total Size**: ~500MB

## Projects Using These Assets

1. **hd-demo-disney-movie-character-app** - Disney characters and movies
2. **hd-demo-sierra-favorite-games-app** - Sierra adventure games

## Last Updated

November 10, 2025
