## Executors
Executors is piece of code that can serve specific **url** or **url pattern**.  
At the moment you can write Executors only in C++.  

### Types
#### StatelessExecutor
_This type of Executors has single instance for all users, so you won't to add specific per user data here(you will need to provide thread safe access to all your data here)_
#### StatefulExecutor
_This type of Executors created for each user during connection. Here you can write all user specific code. Also calls destroy after user disconnected._
#### HeavyOperationStatelessExecutor(thread pool server)
_This type of Executors will run in thread pool. If you have some heavy operation without specific user data you will need to use this Executors otherwise main loop will be blocked until Executor serve request_
#### HeavyOperationStatefulExecutor(thread pool server)
_This type of Executors will run in thread pool. If you have some heavy operation with specific user data you will need to use this Executors otherwise main loop will be blocked until Executor serve request_


## Simple example
```HelloExecutor.h```
```cpp
#pragma once

#include "Executors/BaseStatelessExecutor.h"

namespace executors
{
	class HelloExecutor : public framework::BaseStatelessExecutor
	{
	public:
		HelloExecutor() = default;

		void doGet(framework::HTTPRequest& request, framework::HTTPResponse& response) override;

		~HelloExecutor() = default;
	};
}
```
```HelloExecutor.cpp```
```cpp
#include "HelloExecutor.h"

#include "JSONBuilder.h"

namespace executors
{
	void HelloExecutor::doGet(framework::HTTPRequest& request, framework::HTTPResponse& response)
	{
		response.addBody(json::JSONBuilder(CP_UTF8).appendString("message", "Hello, World!"));
	}

	DECLARE_EXECUTOR(HelloExecutor);
}
```