# News

## 0.3.6

### Improvements

  * GH-75 GH-76: Reduced memory allocation for building XML of deeply
    nested values.
    * `XMLRPC::XMLWriter::Simple#element` may return an `Array`
      instead of a `String` now.
    * Patch by 小田裕人

### Thanks

  * 小田裕人

## 0.3.5

### Improvements

  * GH-70 GH-72: Added support for running tests with Ruby 4.1.
    * Reported by Mamoru TASAKA

### Thanks

  * Mamoru TASAKA

## 0.3.4

### Improvements

  * GH-40: Added accessor methods to `XMLRPC::Config`.
    * Patch by Herwin Weststrate

  * Added REXML dependency.
    * Patch by Herwin Weststrate

  * GH-55: Added support for Nokogiri.
    * Patch by Herwin Weststrate

  * GH-56: Added support for Rack.
    * Patch by Herwin Weststrate

  * GH-59: Dropped support for mod_ruby.
    * Patch by Herwin Weststrate

  * GH-63: Added support for libxml_ruby 6.0.0 or later.
    * Patch by Herwin Weststrate

### Fixes

  * GH-42 GH-43: Fixed a bug that IPv6 address host isn't used.
    * Patch by Herwin Weststrate

### Thanks

  * Herwin Weststrate

## 0.3.3

### Improvements

  * GH-36: Stopped to unmarshal all classes. Classes that include
    `XMLRPC::Marshallable` are only allowed.

    [Patch by ooooooo-q]
    [Found by ooooooo-q and plenumlab separately]

### Thanks

  * ooooooo-q
  * plenumlab

## 0.3.2

### Improvements

  * Added support for Ruby 3.0.
    [GitHub#27][Reported by Herwin Weststrate]

### Thanks

  * Herwin Weststrate

## 0.3.1

### Improvements

  * Added support for comparing `XMLRPC::Base64`.
    [GitHub#14][Patch by Herwin Weststrate]

  * Added support for `application/xml` as `Content-Type`.
    [GitHub#24][Reported by Reiermeyer]

  * Added `XMLRPC::Server#port`.
    [GitHub#17][Reported by Harald Sitter]
    [GitHub#18][Patch by Herwin Weststrate]

### Fixes

  * Fixed a bug that unexpected exception is raised on no data.
    [GitHub#25][Patch by Herwin Weststrate]

### Thanks

  * Herwin Weststrate

  * Reiermeyer

  * Harald Sitter
