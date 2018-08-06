# The Basics

## Configuration
Subserver can be configured in a number of ways to best support your system. 

### Queues
When starting the subserver process with `bundle exec subserver` subserver will start with the `default` queue. This means that any Subscriber that does not specify which queue it belongs to will be loaded by this instance of Subserver.  Breaking your subscribers into queues allows you to control the horizontal scaling by running multiple subserver processes. 

#### For Example
Run subserver using
```bash
bundle exec subserver -q 'critical'
bundle exec subserver -q 'low' -q 'default'
```
And provide the queue in your subscriber class

```ruby
class MyImportantSubscriber
  include Subserver::Subscriber
  subserver_options subscription: 'important-messages', queue: 'critital'
end

class MyImportantSubscriber
  include Subserver::Subscriber
  subserver_options subscription: 'regular-messages', queue: 'low'
end
```

This allows you to independently scale your critical messages based on load. 




