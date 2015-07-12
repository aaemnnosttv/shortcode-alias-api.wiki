## Add a Shortcode Alias

```php
add_shortcode_alias( $tag, $alias_of, $defaults = [ ] );
```
`$tag` - the shortcode tag/name to create.  
`$alias_of` - the tag of the shortcode you wish to alias, aka the target shortcode.  
`$defaults` - _optional_ an array of defaults to use for this alias.

## Remove a Shortcode Alias
```php
remove_shortcode_alias( $tag );
```
`$tag` - the shortcode tag/name to remove.  