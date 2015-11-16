### Logging Amazon Logs to SNS
This has been semi-resolved. SNS publisher will IGNORE any logs coming from the logger called Amazon.

~~If you're adding Amazon events NLog Trace listener, then you go off into an infinite loop and NLog will lock up all your resources.

Workaround:
add the following rules to your NLog config. The final keyword will prevent rules at the bottom from triggering. The "f" and "null" are targets that write to file and 'do nothing'.

```
<logger name="Amazon" minlevel="Debug" writeTo="f" final="true" />
<logger name="Amazon" minlevel="Trace" writeTo="null" final="true" />

```
~~