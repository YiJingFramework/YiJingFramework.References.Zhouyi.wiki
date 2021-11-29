# Translation

A translation file should be given when initializing an instance of `Zhouyi`.

You can pass the translation file's path or a stream, in UTF-8. For example:

```csharp
Zhouyi zhouyi = new Zhouyi("my_translation_file.json");
Stream translationFileStream; // = ...
Zhouyi zhouyi2 = new Zhouyi(translationFileStream);
```

Properties of the hexagrams and trigrams provided by `Zhouyi` with different translations will have different values. But the same hexagrams and trigrams will still be compared equal, regardless of these translation-based properties.

By customize the translation file, you can easily modify the texts or names as you like, or even provide a translation in your language.

The translation file will only be used in the constructor, so it can be immediately disposed after initializing `Zhouyi`, and the instance of `Zhouyi` should be saved and reused since repeatedly reading a translation could be a cost of time.

# Translation File

The translation files can be downloaded [here](https://github.com/YiJingFramework/YiJingFramework.References.Zhouyi.translations.git).

We will appreciate it if you can help provide and correct the translations. Feel free to contact us in [Issues](https://github.com/YiJingFramework/YiJingFramework.References.Zhouyi.translations/issues) and [new pull requests](https://github.com/YiJingFramework/YiJingFramework.References.Zhouyi.translations/pulls) for the translations.

A chinese translation is attached in the zip file of the translation file packer, you can just edit it to make your own translation. Comments and trailing commas are accepted.

# Translation File Packer

The translation file packer, which can be found in the [Releases](https://github.com/YiJingFramework/YiJingFramework.References.Zhouyi/releases), may help minimize the translation file by removing the comments and useless characters, as well as check whether there are missing items or other mistakes in the translation file.

The packer is built against .NET 6 (used to be .NET 5), which means that it almost support every system, but you have to install its runtime first.

To use the packer, just enter `dotnet TranslationFilePacker.dll <InputFile> <OutputFile>` in a command-line shell. For example, `dotnet TranslationFilePacker.dll mytranslation.json out.json` will try packing the `mytranslation.json` in this current directory and write into `out.json`.

And make sure that the packer you are using meets the package version.

As a translator, you might use the packer just to check the contents and publish the unminimized version so that you can leave some related comments. As a package user, you might then use the packer to pack the translation file, both to check its usability and to make the translation reading process become more time saving and space saving, although it won't actually affect a lot.