## create project 
rails new ecommerce-rails -d postgresql -c tailwind

cd ecommerce-rails 

# Don't forget config for (config/database.yml) => username, password (for postgresql)

# start server 
rails s

# create database 
rails db:create

# build crud with scaffold  => (you can access to localhost:3000/products)
rails generate scaffold product name description:rich_text images:attachments price:decimal 

# change and manage database 
rails db:migrate

# install action_text:install 
rails action_text:install

# layout application 
Primary file can be config (background-color or something) for websites.

# Use authentication for user
bundle add devise 
rails g devise:install
rails generate devise:views
rails generate devise admin



