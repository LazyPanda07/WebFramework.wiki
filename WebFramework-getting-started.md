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

	void init(const framework::utility::XMLSettingsParser::ExecutorSettings& settings) override
	{
		helloMessage = settings.initParams.at("Message");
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

web_framework_settings.ini:
[WebServer]
# run in all ips
ip = 0.0.0.0
port = 80
timeout = 0

[WebFramework]
# relative path to .xml from .exe
settingsPath = web.xml
# path to dll that contains executors or current .exe
loadSource[] = current
assetsPath = assets
templatesPath = templates
usingAssetsCache = true

[Logging]
usingLogging = true
dateFormat = DMY
addNewLineAfterLog = true

web.xml:
<?xml version="1.0" encoding="utf-8"?>
<web-app>
  <executor>
    <executor-name>Test</executor-name>
    <route>/</route>
    <load-type>initialization</load-type>
    <init-param>
      <param-name>Message</param-name>
      <param-value>Hello, user</param-value>
    </init-param>
  </executor>
</web-app>
