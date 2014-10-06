* Add `core_ext` to autoload_paths:

```ruby
# config/application.rb
config.autoload_paths += Dir[File.join(Rails.root, "lib", "core_ext", "*.rb")].each {|l| require l }
```

* Create `lib/core_ext` directory.
* Add file with extended code, e.g. `lib/core_ext/string.rb`:

```ruby
class String
  def is_i?
    !!(self =~ /\A[-+]?[0-9]+\z/)
  end
end
```

* Reload application and viola!