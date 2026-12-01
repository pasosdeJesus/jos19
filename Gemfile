# frozen_string_literal: true

source "https://rubygems.org"

git_source(:github) { |repo| "https://github.com/#{repo}.git" }
git_source(:gitlab) { |repo| "https://gitlab.com/#{repo}.git" }

ruby ">= 3.2.0"

gem "apexcharts"

gem "babel-transpiler"

gem "bcrypt"

gem "bootsnap", ">=1.1.0", require: false

gem "cancancan"

gem "cocoon", git: "https://github.com/vtamara/cocoon.git", branch: "new_id_with_ajax" # Formularios anidados (algunos con ajax)

gem "coffee-rails" # CoffeeScript para recuersos .js.coffee y vistas

gem "csv"

gem "devise" # Autenticación

gem "devise-i18n"

gem "execjs"

gem "hotwire-rails"

gem "jbuilder"

gem "jsbundling-rails"

gem "json", "<3"              # Por rails  7

gem "kt-paperclip" # Anexos

gem "libxml-ruby", "< 6.0"

gem "net-smtp"

gem "nokogiri", "1.19.4" # Skip between 1.19.5 and 1.19.7 that use __malloc

gem "odf-report" # Genera ODT

gem "parslet"

gem "pg" # Postgresql

gem "prawn" # Generación de PDF

gem "prawnto_2", require: "prawnto"

gem "prawn-table"

gem "prism", "~> 1.9" # 2.1 falla·

gem "puma"

gem "rack", "~> 2"

gem "rails", "~> 7.2"

gem "rails-i18n"

gem "redcarpet"

gem "rexml"

gem "rspreadsheet"

gem "rubyzip"

gem "sassc-rails" # CSS

gem "simple_form" # Formularios simples

gem "sprockets-rails"

gem "stimulus-rails"

gem "turbo-rails", "~> 1.0"

gem "twitter_cldr" # ICU con CLDR

gem "tzinfo" # Zonas horarias

gem "will_paginate" # Pagina listados

#####
# Motores sobre msip de los que se sobrecargan vistas (deben ponerse en orden
# de apilamiento lógico y no alfabético como las gemas anteriores)

gem "msip", # Motor generico
 git: "https://gitlab.com/pasosdeJesus/msip.git", branch: "v2.2r3.4"
 #path: "../msip-2.2"

gem "mr519_gen", # Motor de gestion de formularios y encuestas
  git: "https://gitlab.com/pasosdeJesus/mr519_gen.git",
  branch: "v2.2r3.4"
# path: "../mr519_gen-2.2"

gem "heb412_gen", # Motor de nube y llenado de plantillas
  git: "https://gitlab.com/pasosdeJesus/heb412_gen.git",
  branch: "v2.2r3.4"
# path: "../heb412_gen-2.2"

gem "sivel2_gen", # Motor de casos de VPS
  git: "https://gitlab.com/pasosdeJesus/sivel2_gen.git",
  branch: "v2.2r3.4"
# path: "../sivel2_gen-2.2"

gem "cor1440_gen", # Motor de proyectos y actividades
  git: "https://gitlab.com/pasosdeJesus/cor1440_gen.git",
  branch: "v2.2r3.4"
# path: "../cor1440_gen-2.2"

group :development, :test do
  gem "brakeman"

  gem "bundler-audit"

  gem "code-scanning-rubocop"

  gem "colorize"

  gem "debug"

  gem "dotenv-rails"

  gem "rails-erd"

  gem "rubocop-minitest"

  gem "rubocop-rails"

  gem "rubocop-shopify"

  gem "thor" # Requerido por rake

  gem "yard"
end

group :development do
  gem "web-console" # ConSola irb en páginas
end

group :test do
  gem "compare-xml"

  gem "connection_pool"

  gem "minitest"

  gem "minitest-reporters"

  gem "rails-controller-testing"

  gem "simplecov"
end
