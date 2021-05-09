Here is example of creating WebFramework application.  

<pre>
#include &lt;iostream>

#include "WebFramework.h"
#include "Utility/StringConversion.h"

using namespace std;

#pragma comment (lib, "WebFramework.lib")

class Test : public framework::BaseStatelessExecutor
{
private:
	string helloMessage;

public:
	Test() = default;

	void init(const framework::utility::JSONSettingsParser::ExecutorSettings& settings) override
	{
		helloMessage = get&lt;string>(settings.initParameters.data.at("Message"))
	}

	void doGet(framework::HTTPRequest&& request, framework::HTTPResponse& response) override
	{
		unique_ptr<unordered_map<string_view, string>> arguments =
			make_unique<unordered_map<string_view, string>>(unordered_map<string_view, string>({ { "pathToTemplate", "template.wfdp" }, { "value", framework::utility::cp1251ToUTF8("Отправить") } }));

		request.sendAssetFile("/index.wfdp", response, arguments);
	}

	void doPost(framework::HTTPRequest&& request, framework::HTTPResponse& response) override
	{
		response.addBody("&lt;h1>Login: " + request.getKeyValueParameters().at("login") + "&lt;/h1>&lt;br>&lt;h1>Password: " + request.getKeyValueParameters().at("password") + "&lt;/h1>");
	}

	~Test() = default;
};

CREATE_BASE_EXECUTOR_SUBCLASS_INSTANCE(Test)

int main(int argc, char** argv)
{
	try
	{
		framework::WebFramework webFramework("../web_framework_settings.ini");
		string s;

		webFramework.startServer();

		while (cin >> s)
		{

		}
	}
	catch (const framework::exceptions::BaseExecutorException& e)
	{
		cout << e.what() << endl;
	}
	catch (const runtime_error& e)
	{
		cout << e.what() << endl;
	}

	return 0;
}
</pre>

# web_framework_settings.json
```yaml
{
  "WebServer": {
    "ip": "0.0.0.0",
    "port": "80",
    "timeout": 0
  },

  "WebFramework": {
    "settingsPaths": [
      "web.json"
    ],
    "loadSources": [
      "current"
    ],
    "assetsPath": "assets",
    "templatesPath": "templates",
    "usingAssetsCache": true,
    "webServerType": "threadPool",
    "HTTPS": {
      "useHTTPS": false,
      "pathToCertificate": "certificates/cert.pem",
      "pathToKey": "certificates/key.pem"
    }
  },

  "Logging": {
    "usingLogging": true,
    "dateFormat": "DMY",
    "addNewLineAfterLog": true
  },

  "ThreadPoolServer": {
    "threadCount": 0
  }
}
```
# web.json
```yaml
{
  "Test": {
      "route": "/",
      "loadType": "initialization",
      "initParameters": {
          "Message": "Hello, user"
      }
  }
}
```