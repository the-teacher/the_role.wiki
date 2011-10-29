``` ruby
class PagesController < ApplicationController
  # the_role_object method require current_user helper
  # current_user helper must be defined with your authentication solution
  # Devise, Authlogic, Sorcery, Restful Authentication...
  before_filter :login_require,     :except => [:index]
  before_filter :the_role_require,  :except => [:index]

  before_filter :find_page,         :only => [:show, :edit, :update, :destroy]
  before_filter :the_role_object,   :only => [:show, :edit, :update, :destroy]
  before_filter :the_owner_require, :only => [:show, :edit, :update, :destroy]

  def index
    @pages = Page.all
  end

  def new
    @page = Page.new
  end

  def show; end
  def edit; end

  def create
    @page = Page.new(params[:page])
    if @page.save
      redirect_to @page, notice: 'Page was successfully created.'
    else
      render action: "new"
    end
  end

  def update
    if @page.update_attributes(params[:page])
      redirect_to @page, notice: 'Page was successfully updated.'
    else
      format.html { render action: "edit" }
    end
  end

  def destroy
    @page.destroy
    redirect_to pages_url
  end

  private

  def login_require
    redirect root_path unless current_user
  end

  def find_page
    @page = Page.find(params[:id])
  end

  def current_user
    User.first
  end
end
```