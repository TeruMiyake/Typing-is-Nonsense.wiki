# Unity Environment
## Editor Version
Unity Editor Ver. 2020.3.24f1

## Additional Unity Packages
### Official Packages (Packages from Unity Technologies)
* Input System 1.2.0
* TextMeshPro Ver. 3.0.6
    * TMP Essential Resources

### Unofficial Packages (Third-party packages)
* [Simple Vector Icons](https://assetstore.unity.com/packages/2d/gui/icons/simple-vector-icons-101218) Ver. 0.7
    * [Unity Asset Store Single Entity License](https://unity.com/legal/as-terms)
    * Not included in the GitHub repository
    
* [XCharts](https://github.com/XCharts-Team/XCharts) Ver. 2.6.0
    * MIT License
    * Included in the GitHub repository

## Unity Project Settings
### Player Configuration
```
Project Settings -> Player -> Configuration
```
#### Scripting Backend
Mono
#### Api Compatibility Level
.NET Standard 2.0
#### Active Input Handling
Both
* I forgot why I set to "Both" (using both Input System and Input manager).
* But maybe...
    * Input System is used to handle keyboard input,
    * Input Manager is used to handle mouse input. 