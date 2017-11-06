From discussion [#727-issue-230686783](https://github.com/reactjs/react-rails/issues/727#issue-230686783)

Untested:
If you want code chunking, you can pass false to require.context, which will stop webpack from requiring all subdirectories automatically.
```
componentRequireContext = require.context("components", false)
```