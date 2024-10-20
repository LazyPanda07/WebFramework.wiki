# Available APIs

## C++
### Installation
#### Linux
```bash
curl -s --compressed "https://LazyPanda07.github.io/web_framework_ppa/KEY.gpg" | gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/web_framework_ppa.gpg >/dev/null
sudo curl -s --compressed -o /etc/apt/sources.list.d/web_framework.list "https://LazyPanda07.github.io/web_framework_ppa/web_framework.list"
sudo apt update
```
##### web-framework
_Package with shared libraries for running production web application_

##### web-framework-dev
_Package for development with public API_

##### web-framework-static-dev
_Package for development with static linking_

#### Windows
Download [latest release](https://github.com/LazyPanda07/WebFramework/releases/latest)

## C
### Installation
#### Linux
```bash
curl -s --compressed "https://LazyPanda07.github.io/web_framework_ppa/KEY.gpg" | gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/web_framework_ppa.gpg >/dev/null
sudo curl -s --compressed -o /etc/apt/sources.list.d/web_framework.list "https://LazyPanda07.github.io/web_framework_ppa/web_framework.list"
sudo apt update
```
##### web-framework
_Package with shared libraries for running production web application_

##### web-framework-dev
_Package for development with public API_

#### Windows
Download [latest release](https://github.com/LazyPanda07/WebFramework/releases/latest)


## Python
### Installation
#### Windows
```cmd
pip install web_framework_api
```
#### Linux
```bash
pip3 install web_framework_api
```


### Sample
Small guide for running first WebFramework [web application](https://github.com/LazyPanda07/WebFramework/tree/master/API/python_api#quick-start)

## C# (.NET 8.0)
### Installation
Install via [Nuget](https://www.nuget.org/packages/WebFrameworkCSharpAPI/)

### Sample
Small guide for running first WebFramework [web application](https://github.com/LazyPanda07/WebFramework/tree/master/API/CSharp_API#quick-start)

## Flutter (Windows, Android)
### Installation
Add that line in ```pubspec.yaml``` in ```dependencies``` section
```bash
web_framework_flutter_api: ^1.0.0
```
### Sample
Small guide for running first WebFramework [web application](https://github.com/LazyPanda07/WebFramework/tree/master/API/web_framework_flutter_api#quick-start)
