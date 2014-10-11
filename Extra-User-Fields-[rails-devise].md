1. Create a custom `RegistrationsController`, inherited from `Devise::RegistrationsController`:

```ruby
class RegistrationsController < Devise::RegistrationsController
  before_filter :configure_permitted_parameters, :only => [:create, :update]

  protected

  def configure_permitted_parameters
    devise_parameter_sanitizer.for(:sign_up) { |u| u.permit(:name, :email, :password) }
    devise_parameter_sanitizer.for(:account_update) { |u| u.permit(:name, :email, :password, :password_confirmation, :current_password) }
  end
end
```

2. Modify `routes.rb` to ensure `:users` for devise is assigned to new controller:

```ruby
devise_for :users, :controllers => { :registrations => "registrations" }
```

3. `:sign_up` is for regstration, `:account_update` is for editing.
4. Fields passed into sanitizer qualify as `Strong Parameters`.
5. Make necessary edits to `Devise-inherited views`.