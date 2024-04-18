# GML-Extended
> A GameMaker extension to complement GameMaker Studio 2.3+ built-in functions.

### Table of Contents
1. [Installation](#installation)
2. [Documentation](#documentation)
3. [Contributing](#contributing)
4. [License](#license)
5. [Versioning & Compatibility](#versioning--compatibility)

---

### Versioning & Compatibility

Any of the releases of this extension are compatible with GameMaker Studio from versions 2.3 to 2022.9 (Including 2022.x LTS). But the table below shows the compatibility of each release.

✅: Fully compatible. (\*: Recommended for this version.)

⚠️: Compatible but could have some compatibility issues with the new features of the version.

❌: Not compatible.

| GameMaker Version | GML-Ext v1.0.0 | GML-Ext v1.1.x | GML-Ext v1.2.x | GML-Ext v1.3.x | GML-Ext v1.4.x |
| ----------------: | :------------: | :------------: | :------------: | :------------: | :------------: |
|      Studio 1.4.x |       ❌       |       ❌       |       ❌       |       ❌       |       ❌       |
|    Studio 2 - 2.2 |       ❌       |       ❌       |       ❌       |       ❌       |       ❌       |
|      Studio 2.3.x |       ✅       |      ✅\*      |       ❌       |       ❌       |       ❌       |
|        2022.x LTS |       ✅       |      ✅\*      |       ❌       |       ❌       |       ❌       |
|   2022.1 - 2022.9 |       ⚠️       |      ✅\*      |       ⚠️       |       ❌       |       ❌       |
|           2022.11 |       ❌       |       ⚠️       |      ✅\*      |       ⚠️       |       ❌       |
|   2023.1 - 2023.3 |       ❌       |       ⚠️       |       ✅       |      ✅\*      |       ⚠️       |
|           2023.4+ |       ❌       |       ❌       |       ❌       |       ✅       |      ✅\*      |

There's also branches for each GameMaker version. You can find them in the [branches page](https://github.com/DAndrewBox/GML-Extended/branches), or by clicking the links below.

- [**main**](https://github.com/DAndrewBox/GML-Extended) for the most recent version in the compatibility table.
- [**GML-Ext-v1.1.x**](https://github.com/DAndrewBox/GML-Extended/tree/GML-Ext-v1.1.x) for GameMaker Versions 2.3.x, 2022.1-9 and 2022.x LTS.
- [**GML-Ext-v1.3.x**](https://github.com/DAndrewBox/GML-Extended/tree/GML-Ext-v1.3.x) for GameMaker Versions 2023.1 - 2023.3.

#### For versions before 2022.11 I recommend using [**GML-Ext-v1.1.x**](https://github.com/DAndrewBox/GML-Extended/tree/GML-Ext-v1.1.x) due to versions 2022.11+ have new array and string functions that were not available in previous versions and now share the same name and functionality than the ones in the GML-Extended, so those functions were removed from the extension to prioritize compatibility and prevent conflicts.

---

### Documentation

The documentation is also available in the `Docs` folder of this repository or pressing the links below.

#### Core Functions

This are needed for the extension to work and must be always imported. Without these, the extension will not work.

- [**Arrays**](Docs/Core/Arrays.md)
- [**Colors**](Docs/Core/Colors.md)
- [**Files**](Docs/Core/Files.md)
- [**Math**](Docs/Core/Math.md)
- [**Shortcuts**](Docs/Core/Shortcuts.md)
- [**Strings**](Docs/Core/Strings.md)
- [**Structs**](Docs/Core/Structs.md)

#### Optional Functions

This are optional functions that you can import if you need them. You can import them all or just the ones you need.

- [**Draw**](Docs/Optional/Draw.md)
- [**Ease**](Docs/Optional/Ease.md)
- [**Game**](Docs/Optional/Game.md)
- [**Images**](Docs/Optional/Images.md)
- [**Instances & Events**](Docs/Optional/Instances_and_Events.md)
- [**Layers**](Docs/Optional/Layers.md)
- [**Time**](Docs/Optional/Time.md)

#### Experimental Functions

This are experimental functions that are still in development and are not recommended to use in production, these functions are subject to change and may be removed or implemented on another library in the future.

- [**HTTP**](Docs/Experimental/HTTP.md)
- [**Logger**](Docs/Experimental/Logger.md)
- [**Server (TCP)**](Docs/Experimental/ServerTCP.md)
- [**Shaders**](Docs/Experimental/Shaders.md)
- [**Sprites**](Docs/Experimental/Sprites.md)
- [**Surfaces**](Docs/Experimental/Surfaces.md)

**There's also an "Obsolete" folder with functions that are no longer needed or have been replaced by other functions**, these are kept for compatibility reasons you can still use them but they are not recommended to use in new projects. If you are using any of these functions, you should consider replacing them with the new ones. **Importing this folder is not recommended** if you are not using any of these functions and could break your project if you are using them.

---