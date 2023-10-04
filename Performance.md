Based on discussions at [#773](https://github.com/reactjs/react-rails/issues/773) and [#828](https://github.com/reactjs/react-rails/pull/828)

From https://reactjs.org/docs/perf.html
> As of React 16, react-addons-perf is not supported. Please use your browser’s profiling tools to get insight into which components re-render.

React-Rails 2.3.x was the last version on React 15 that has react-addons-perf
## How to measure
### How to test Client Performance
You can use standard browser tools:
[Chrome Lighthouse Audit](https://developers.google.com/web/updates/2017/05/devtools-release-notes#lighthouse)

The most interesting statistics to measure are "Perceptual Speed" and "First Interactive", they show how soon someone could see something, and how soon it actually finished loading most of the page.

Run the audit until the numbers roughly stabilize, 3 runs is enough for most meaningful changes.

### How to test Server Performance

Wrap specific components using the Rails view-helper in a [call to benchmark](https://apidock.com/rails/ActiveSupport/Benchmarkable/benchmark)
```erb
<% benchmark 'Root of SPA' do %>
  <%= render_component "WholePageContainer", @large_data_blob %>
<% end %>
```

If you want to measure all components, you may want to wrap the render_component view-helper itself.
```rb
def render_component name, props, prerender
  benchmark("Component #{name}") do
    react_component name, props, prerender: prerender
  end
end
```

### How use instrumentation for Server Performance monitoring
If you're using a tool like Scout, Appsignal, Skylight, NewRelic or others, you may want longer term instrumentation.
http://guides.rubyonrails.org/active_support_instrumentation.html

This project gives some direction if you wish to implement this yourself.
https://github.com/pboling/react-rails-benchmark_renderer

## Client only vs Server + Client performance

Thanks to [@arnoldclark](https://github.com/arnoldclark) for stats and dev time provided.

TLDR:
Server-side rendering + Hydrate is faster perceived and first interactive than any other option.

### Rendering Serverside + React.Render (React_UJS 2.4.0)
- 4.0s Interactive
- 2.3s Perceived
<img width="729" alt="screen shot 2017-11-03 at 20 09 09" src="https://user-images.githubusercontent.com/637868/32393790-e104fef8-c0d2-11e7-8465-cf9fe37df67b.png">

### Rendering Clientside
- 3.0s Interactive
- 2.7s Perceived
<img width="720" alt="screen shot 2017-11-03 at 20 08 15" src="https://user-images.githubusercontent.com/637868/32393778-d68c27a8-c0d2-11e7-8965-48846198d850.png">

### Rendering Serverside + React.Hydrate (React_UJS 2.4.1+)
- 2.7s Interactive
- 2.4s Perceived
<img width="713" alt="screen shot 2017-11-03 at 20 41 56" src="https://user-images.githubusercontent.com/637868/32395065-8189488a-c0d7-11e7-890a-3d6055de65d7.png">