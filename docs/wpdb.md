
# wpdb
___
WordPress Database Access Abstraction Object

### Description
___

It is possible to replace this class with your own by setting the $wpdb global variable in wp-content/db.php file to your class. The wpdb class will still be included, so you can extend it or simply use your own.

## Synopsis
___

```php
class wpdb {

  /* No Public Constants */

  /* Public Properties */
  public string $base_prefix ;
  public string $blog_versions ;
  public int $blogid = 0;
  public string $blogmeta ;
  public string $blogs ;
  public string $charset ;
  public string $collate ;
  public string $commentmeta ;
  public string $comments ;
  public array $field_types = [];
  public string $func_call ;
  public array $global_tables = ['users', 'usermeta',];
  public int $insert_id = 0;
  public bool $is_mysql ;
  public string $last_error = '';
  public array $last_query ;
  public array|null $last_result ;
  public string $links ;
  public array $ms_global_tables = ['blogs', 'blogmeta', 'signups', 'site', 'sitemeta', 'sitecategories', 'registration_log', 'blog_versions',];
  public int $num_queries = 0;
  public int $num_rows = 0;
  public array $old_tables = ['categories', 'post2cat', 'link2cat',];
  public string $options ;
  public string $postmeta ;
  public string $posts ;
  public string $prefix = '';
  public array[] $queries ;
  public bool $ready = FALSE;
  public string $registration_log ;
  public int $rows_affected = 0;
  public bool $show_errors = FALSE;
  public string $signups ;
  public string $site ;
  public string $sitecategories ;
  public int $siteid = 0;
  public string $sitemeta ;
  public bool $suppress_errors = FALSE;
  public array $tables = ['posts', 'comments', 'links', 'options', 'postmeta', 'terms', 'term_taxonomy', 'term_relationships', 'termmeta', 'commentmeta',];
  public string $term_relationships ;
  public string $term_taxonomy ;
  public string $termmeta ;
  public string $terms ;
  public string $usermeta ;
  public string $users ;

  /* Public Methods */
  public __construct ( string $dbuser, string $dbpassword, string $dbname, string $dbhost ) { }
  public __destruct (  ) : true { }
  public __get ( string $name ) : mixed { }
  public __isset ( string $name ) : bool { }
  public __set ( string $name, mixed $value ) { }
  public __unset ( string $name ) { }
  public _escape ( string|array $data ) : string|array { }
  public _insert_replace_helper ( string $table, array $data, array|string $format = NULL, string $type = 'INSERT' ) : int|false { }
  public _real_escape ( string $string ) : string { }
  public _weak_escape ( string $string ) : string { }
  public add_placeholder_escape ( string $query ) : string { }
  public bail ( string $message, string $error_code = '500' ) : false|void { }
  public check_connection ( bool $allow_bail = TRUE ) : bool|void { }
  public check_database_version (  ) : WP_Error|void { }
  public close (  ) : bool { }
  public db_connect ( bool $allow_bail = TRUE ) : bool { }
  public db_version (  ) : null|string { }
  public delete ( string $table, array $where, array|string $where_format = NULL ) : int|false { }
  public determine_charset ( string $charset, string $collate ) : array { }
  public esc_like ( string $text ) : string { }
  public escape ( mixed $data ) : mixed { }
  public escape_by_ref ( string &$string ) { }
  public flush (  ) { }
  public get_blog_prefix ( int $blog_id = NULL ) : string { }
  public get_caller (  ) : string { }
  public get_charset_collate (  ) : string { }
  public get_col ( string|null $query = NULL, int $x = 0 ) : array { }
  public get_col_charset ( string $table, string $column ) : string|false|WP_Error { }
  public get_col_info ( string $info_type = 'name', int $col_offset = -1 ) : mixed { }
  public get_col_length ( string $table, string $column ) : array|false|WP_Error { }
  public get_results ( string $query = NULL, string $output = 'OBJECT' ) : array|object|null { }
  public get_row ( string|null $query = NULL, string $output = 'OBJECT', int $y = 0 ) : array|object|null|void { }
  public get_var ( string|null $query = NULL, int $x = 0, int $y = 0 ) : string|null { }
  public has_cap ( string $db_cap ) : int|false { }
  public hide_errors (  ) : bool { }
  public init_charset (  ) { }
  public insert ( string $table, array $data, array|string $format = NULL ) : int|false { }
  public parse_db_host ( string $host ) : array|bool { }
  public placeholder_escape (  ) : string { }
  public prepare ( string $query, array|mixed $args, mixed $args,... ) : string|void { }
  public print_error ( string $str = '' ) : false|void { }
  public query ( string $query ) : int|bool { }
  public remove_placeholder_escape ( string $query ) : string { }
  public replace ( string $table, array $data, array|string $format = NULL ) : int|false { }
  public select ( string $db, resource|null $dbh = NULL ) { }
  public set_blog_id ( int $blog_id, int $network_id = 0 ) : int { }
  public set_charset ( resource $dbh, string $charset = NULL, string $collate = NULL ) { }
  public set_prefix ( string $prefix, bool $set_table_names = TRUE ) : string|WP_Error { }
  public set_sql_mode ( array $modes = [] ) { }
  public show_errors ( bool $show = TRUE ) : bool { }
  public strip_invalid_text_for_column ( string $table, string $column, string $value ) : string|WP_Error { }
  public supports_collation (  ) : bool { }
  public suppress_errors ( bool $suppress = TRUE ) : bool { }
  public tables ( string $scope = 'all', bool $prefix = TRUE, int $blog_id = 0 ) : array { }
  public timer_start (  ) : true { }
  public timer_stop (  ) : float { }
  public update ( string $table, array $data, array $where, array|string $format = NULL, array|string $where_format = NULL ) : int|false { }

}  
```



## Table of Contents
___
### Properties
___
* [base_prefix](wpdb~$base_prefix) - WordPress base table prefix.
* [blog_versions](wpdb~$blog_versions) - Multisite Blog Versions table
* [blogid](wpdb~$blogid) - Blog ID.
* [blogmeta](wpdb~$blogmeta) - Multisite Blog Metadata table
* [blogs](wpdb~$blogs) - Multisite Blogs table
* [charset](wpdb~$charset) - Database table columns charset
* [collate](wpdb~$collate) - Database table columns collate
* [commentmeta](wpdb~$commentmeta) - WordPress Comment Metadata table
* [comments](wpdb~$comments) - WordPress Comments table
* [field_types](wpdb~$field_types) - Format specifiers for DB columns. Columns not listed here default to %s. Initialized during WP load.
* [func_call](wpdb~$func_call) - A textual description of the last query/get_row/get_var call
* [global_tables](wpdb~$global_tables) - List of WordPress global tables
* [insert_id](wpdb~$insert_id) - The ID generated for an AUTO_INCREMENT column by the previous query (usually INSERT).
* [is_mysql](wpdb~$is_mysql) - Whether MySQL is used as the database engine.
* [last_error](wpdb~$last_error) - The last error during query.
* [last_query](wpdb~$last_query) - Last query made
* [last_result](wpdb~$last_result) - Results of the last query made
* [links](wpdb~$links) - WordPress Links table
* [ms_global_tables](wpdb~$ms_global_tables) - List of Multisite global tables
* [num_queries](wpdb~$num_queries) - Amount of queries made
* [num_rows](wpdb~$num_rows) - Count of rows returned by previous query
* [old_tables](wpdb~$old_tables) - List of deprecated WordPress tables
* [options](wpdb~$options) - WordPress Options table
* [postmeta](wpdb~$postmeta) - WordPress Post Metadata table
* [posts](wpdb~$posts) - WordPress Posts table
* [prefix](wpdb~$prefix) - WordPress table prefix
* [queries](wpdb~$queries) - Log of queries that were executed, for debugging purposes.
* [ready](wpdb~$ready) - Whether the database queries are ready to start executing.
* [registration_log](wpdb~$registration_log) - Multisite Registration Log table
* [rows_affected](wpdb~$rows_affected) - Count of affected rows by previous query
* [show_errors](wpdb~$show_errors) - Whether to show SQL/DB errors.
* [signups](wpdb~$signups) - Multisite Signups table
* [site](wpdb~$site) - Multisite Sites table
* [sitecategories](wpdb~$sitecategories) - Multisite Sitewide Terms table
* [siteid](wpdb~$siteid) - Site ID.
* [sitemeta](wpdb~$sitemeta) - Multisite Site Metadata table
* [suppress_errors](wpdb~$suppress_errors) - Whether to suppress errors during the DB bootstrapping.
* [tables](wpdb~$tables) - List of WordPress per-blog tables
* [term_relationships](wpdb~$term_relationships) - WordPress Term Relationships table
* [term_taxonomy](wpdb~$term_taxonomy) - WordPress Term Taxonomy table
* [termmeta](wpdb~$termmeta) - WordPress Term Meta table.
* [terms](wpdb~$terms) - WordPress Terms table
* [usermeta](wpdb~$usermeta) - WordPress User Metadata table
* [users](wpdb~$users) - WordPress Users table

### Methods
___
* [__construct](wpdb~__construct) - Connects to the database server and selects a database
* [__destruct](wpdb~__destruct) - PHP5 style destructor and will run when database object is destroyed.
* [__get](wpdb~__get) - Makes private properties readable for backward compatibility.
* [__isset](wpdb~__isset) - Makes private properties check-able for backward compatibility.
* [__set](wpdb~__set) - Makes private properties settable for backward compatibility.
* [__unset](wpdb~__unset) - Makes private properties un-settable for backward compatibility.
* [_escape](wpdb~_escape) - Escape data. Works on arrays.
* [_insert_replace_helper](wpdb~_insert_replace_helper) - Helper function for insert and replace.
* [_real_escape](wpdb~_real_escape) - Real escape, using mysqli_real_escape_string() or mysql_real_escape_string()
* [_weak_escape](wpdb~_weak_escape) - Do not use, deprecated.
* [add_placeholder_escape](wpdb~add_placeholder_escape) - Adds a placeholder escape string, to escape anything that resembles a printf() placeholder.
* [bail](wpdb~bail) - Wraps errors in a nice header and footer and dies.
* [check_connection](wpdb~check_connection) - Checks that the connection to the database is still up. If not, try to reconnect.
* [check_database_version](wpdb~check_database_version) - Whether MySQL database is at least the required minimum version.
* [close](wpdb~close) - Closes the current database connection.
* [db_connect](wpdb~db_connect) - Connect to and select database.
* [db_version](wpdb~db_version) - Retrieves the MySQL server version.
* [delete](wpdb~delete) - Delete a row in the table
* [determine_charset](wpdb~determine_charset) - Determines the best charset and collation to use given a charset and collation.
* [esc_like](wpdb~esc_like) - First half of escaping for LIKE special characters % and _ before preparing for MySQL.
* [escape](wpdb~escape) - Do not use, deprecated.
* [escape_by_ref](wpdb~escape_by_ref) - Escapes content by reference for insertion into the database, for security
* [flush](wpdb~flush) - Kill cached query results.
* [get_blog_prefix](wpdb~get_blog_prefix) - Gets blog prefix.
* [get_caller](wpdb~get_caller) - Retrieve the name of the function that called wpdb.
* [get_charset_collate](wpdb~get_charset_collate) - The database character collate.
* [get_col](wpdb~get_col) - Retrieve one column from the database.
* [get_col_charset](wpdb~get_col_charset) - Retrieves the character set for the given column.
* [get_col_info](wpdb~get_col_info) - Retrieve column metadata from the last query.
* [get_col_length](wpdb~get_col_length) - Retrieve the maximum string length allowed in a given column. The length may either be specified as a byte length or a character length.
* [get_results](wpdb~get_results) - Retrieve an entire SQL result set from the database (i.e., many rows)
* [get_row](wpdb~get_row) - Retrieve one row from the database.
* [get_var](wpdb~get_var) - Retrieve one variable from the database.
* [has_cap](wpdb~has_cap) - Determine if a database supports a particular feature.
* [hide_errors](wpdb~hide_errors) - Disables showing of database errors.
* [init_charset](wpdb~init_charset) - Set $this->charset and $this->collate
* [insert](wpdb~insert) - Insert a row into a table.
* [parse_db_host](wpdb~parse_db_host) - Parse the DB_HOST setting to interpret it for mysqli_real_connect.
* [placeholder_escape](wpdb~placeholder_escape) - Generates and returns a placeholder escape string for use in queries returned by ::prepare().
* [prepare](wpdb~prepare) - Prepares a SQL query for safe execution. Uses sprintf()-like syntax.
* [print_error](wpdb~print_error) - Print SQL/DB error.
* [query](wpdb~query) - Perform a MySQL database query, using current database connection.
* [remove_placeholder_escape](wpdb~remove_placeholder_escape) - Removes the placeholder escape strings from a query.
* [replace](wpdb~replace) - Replace a row into a table.
* [select](wpdb~select) - Selects a database using the current database connection.
* [set_blog_id](wpdb~set_blog_id) - Sets blog id.
* [set_charset](wpdb~set_charset) - Sets the connection's character set.
* [set_prefix](wpdb~set_prefix) - Sets the table prefix for the WordPress tables.
* [set_sql_mode](wpdb~set_sql_mode) - Change the current SQL mode, and ensure its WordPress compatibility.
* [show_errors](wpdb~show_errors) - Enables showing of database errors.
* [strip_invalid_text_for_column](wpdb~strip_invalid_text_for_column) - Strips any invalid characters from the string for a given table and column.
* [supports_collation](wpdb~supports_collation) - Whether the database supports collation.
* [suppress_errors](wpdb~suppress_errors) - Whether to suppress database errors.
* [tables](wpdb~tables) - Returns an array of WordPress tables.
* [timer_start](wpdb~timer_start) - Starts the timer, for debugging purposes.
* [timer_stop](wpdb~timer_stop) - Stops the debugging timer.
* [update](wpdb~update) - Update a row in the table


### See Also
___
* [https://codex.wordpress.org/Function_Reference/wpdb_Class](https://codex.wordpress.org/Function_Reference/wpdb_Class)


### Changelog
___

|Version|Description|
|---|---|
|0.71|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)