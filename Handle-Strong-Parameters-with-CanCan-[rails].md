* Add `before_filter` to `ApplicationController`:

```ruby
  before_filter do
    resource = controller_name.singularize.to_sym
    method = "#{resource}_params"
    params[resource] &&= send(method) if respond_to?(method, true)
  end
```

* Add `load_and_authorize_resource` to top of appropriate custom controllers.
* Add private method within controller to retrieve strong parameters:

```ruby
def character_params
  params.require(:character).permit(:name,
                                    :realm,
                                    :region)
end
```