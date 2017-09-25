`KSPDev Utils` offers a variety of tools to simplify the localization support in your mods. Moreover, if your mod is 100% compliant with the Utils approach, you can use the full potential of the [localization tool](https://github.com/ihsoft/KSPDev_LocalizationTool) to prepare the first localization friendly release.

The detailed documentation of the localization classes can be found on the [Utils documentation site](http://ihsoft.github.io/KSPDev/Utils/html/T_KSPDev_GUIUtils_LocalizableMessage.htm). In this article we will only cover the key changes that are needed to make the mod fully compatible with the `KSPDev` approach.

# Simple GUI strings

A good programming technique assumes that you never use "magic constants" in the code. That is, you don't put numbers or string literals in the functional code. Instead, you create a constant at the top of the module, with all the comments necessary, and then use it in the functional code. E.g. consider this _bad style_ code:
```c#
public void OnGUI() {
  GUILayout.Label("Hello world!");
}
```

A more nice code of the same functionality would look like this:
```c#
#region GUI strings
// The string to present each time the module presents a GUI.
const string HelloWorldTxt = "Hello world!";
#endregion

public void OnGUI() {
  GUILayout.Label(HelloWorldTxt);
}
```

And if your code is already this nice, it's really easy to convert it into the KSPDev localization standard:
```c#
#region GUI strings
// The string to present each time the module presents a GUI.
static readonly Message HelloWorldTxt = new Message("#tag001", "Hello world!");
#endregion

public void OnGUI() {
  GUILayout.Label(HelloWorldTxt);
}
```

Once you did it, the string will start reading it's localizable value from a corresponded localization file. And if there is no such a file, or the tag is not defined there, then the default text will be used. What is even more cool, is that the localization tool will be able to find this declaration and extract it when preparing a localization file!

And did you notice there is a comment to the constant, which explains when and how the string is used in the code? It would be great to provide this context to the community translators, who will be translating your mod to the languages you have no idea about. `KSPDev` can do it for you, and the localization tool will pick it up just fine:
```c#
#region GUI strings
static readonly Message HelloWorldTxt = new Message(
    "#tag001",
    defaultTemplate: "Hello world!",
    description: "The string to present each time the module presents a GUI.");
#endregion

public void OnGUI() {
  GUILayout.Label(HelloWorldTxt);
}
```

The text you've provided in the `description` argument will be presented in the localization file as a comment. It will help the translator to give the proper translation.
