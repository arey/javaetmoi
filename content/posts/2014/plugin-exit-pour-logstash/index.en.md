---
author: Antoine Rey
categories:
  - experience-report
date: "2014-11-09T11:15:07+00:00"
toc: true
thumbnail: logstash.png
usePageBundles: true
summary: |-
  The goal of this post is to present a use case for the **exit plugin** for LogStash.
  A common use of LogStash is to feed Elasticsearch from log files.
  Extensible through a plugin mechanism, LogStash can handle several types of sources and several types of destinations.
  **An alternative use of LogStash is to run it as an indexing batch job**. The file to index has an end.
  And **the user wants LogStash to stop once the data has been imported**.
tags:
  - elasticsearch
  - jruby
  - logstash
  - plugin
title: Exit plugin for LogStash
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2014/11/exit-plugin-for-logstash/

---
[![logstash:right](logstash.png)](logstash.png) The goal of this post is to present a use case for the **exit plugin** for LogStash.
A common use of LogStash is to feed Elasticsearch from log files.
Extensible through a plugin mechanism, LogStash can handle several types of sources and several types of destinations.
**An alternative use of LogStash is to run it as an indexing batch job**. The file to index has an end.
And **the user wants LogStash to stop once the data has been imported**.

## A possible solution

Like the `tail` command, LogStash is designed to wait for more content to be added to a file. **It has no notion of end of file**.
A first step is therefore to tell LogStash that the last line of the file has been reached and that it can stop.
A possible solution is given as an answer to
[the question "How to automatically kill a logstash agent when tests are done" asked on Stack Overflow](http://stackoverflow.com/questions/18299337/how-to-automatically-kill-a-logstash-agent-when-tests-are-done).
It consists of **adding an `endfile` tag** when a pattern is detected in the message (the line) that has just been read, here the string `END FILE`:

```js
filter {
  if [message] =~ "^END FILE" {
    mutate {
      add_tag => ["endfile"]
    }
  }
}
```

The tag is added in the `filter` section.
This solution requires having control over the file: either by generating it, or by being able to append an END FILE line to it.

In the `output` section, before writing the message, we check whether the `endfile` tag exists.
If it does, we quit the LogStash agent by calling the exit plugin:

```js
output {
  if "endfile" in [tags] {
      exit  { }
  }
  stdout { }
}
```

## The exit plugin

The exit plugin for LogStash is written in **JRuby**. It has been tested with **LogStash 1.4.2**.
Its source code is available in the [https://github.com/arey/logstash-exit-plugin](https://github.com/arey/logstash-exit-plugin) repo.

The following commands let you fetch it and test it:

1. git clone https://github.com/arey/logstash-exit-plugin.git
1. cd logstash-exit-plugin
1. `set LOGSTASH_HOME=<your logstash installation directory>`
1. `%LOGSTASH_HOME%\bin\logstash agent --pluginpath .\plugins -f exit-example.conf`

One side effect of the way this plugin is implemented is that the JVM stops abruptly.
And this happens while the plugins in charge of writing the messages may still have data to flush.
The plugin lets you work around this problem by allowing for a pause before the sudden shutdown of the JVM (`pause_second` parameter).
Although it is not a 100% guarantee, a 10-second pause should give the writers enough time to finish their job.

Another use of this plugin is to exit LogStash as soon as an error is encountered.
The `exit_code` parameter lets you specify the error code returned by the JVM to the caller.

For the more curious among you, the plugin code is as trivial as it gets:

```ruby
class LogStash::Outputs::Exit < LogStash::Outputs::Base
  config_name 'exit'
  milestone 1

  config :pause_second, :validate => :number, :default => 0
  config :exit_code, :validate => :number, :default => 0

  # ...

  public
  def receive(event)
    return unless output?(event)
    # thread.raise(LogStash::ShutdownSignal)
    sleep @pause_second
    exit @exit_code
  end

end #class LogStash::Outputs::Exit
```

## Conclusion

For want of a better solution, the exit plugin abruptly exits the JVM (equivalent to a `System.exit()`).
A more elegant solution would be to ask LogStash to stop and to be able to propagate the `LogStash::ShutdownSignal` event.
I am calling on the LogStash community to tell me how to go about it.

Finally, while this plugin is attached to the `output` section, a similar one could also be written for the `filter` section. Over to you!
