In this tutorial I am going to show you how to create a dynamic stylesheet to use for SMOF. The reason for a dynamic stylesheet is that it will allow you to echo out variables for different design options. 

**Step 1**

Open your functions.php file. This file can be found in wp-content/themes/YOURTHEME.

Somewhere inside your functions file you will find a code that looks like the one below. It's ok if yours is slightly different then mine.

``if( !function_exists("wp_bootstrap_theme_styles") ) {  
    function wp_bootstrap_theme_styles() { 
        // This is the compiled css file from LESS - this means you compile the LESS file locally and put it in the appropriate directory if you want to make any changes to the master bootstrap.css.
        wp_register_style( 'wpbs', get_template_directory_uri() . '/library/dist/css/styles.f6413c85.min.css', array(), '1.0', 'all' );
        wp_enqueue_style( 'wpbs' );

        // For child themes
        wp_register_style( 'wpbs-style', get_stylesheet_directory_uri() . '/style.css', array(), '1.0', 'all' );
        wp_enqueue_style( 'wpbs-style' );
		
     }
    }
   add_action( 'wp_enqueue_scripts', 'wp_bootstrap_theme_styles' );``

We want to add the following two lines of code into this function right before the closing } }.

`wp_register_style( 'dy_custom', get_bloginfo( 'url' ) . '/?my-custom-content=css', '1.0', 'all' );
wp_enqueue_style( 'dy_custom' );`

Your function should look like this once your done.

`if( !function_exists("wp_bootstrap_theme_styles") ) {  
    function wp_bootstrap_theme_styles() { 
        // This is the compiled css file from LESS - this means you compile the LESS file locally and put it in the appropriate directory if you want to make any changes to the master bootstrap.css.
        wp_register_style( 'wpbs', get_template_directory_uri() . '/library/dist/css/styles.f6413c85.min.css', array(), '1.0', 'all' );
        wp_enqueue_style( 'wpbs' );

        // For child themes
        wp_register_style( 'wpbs-style', get_stylesheet_directory_uri() . '/style.css', array(), '1.0', 'all' );
        wp_enqueue_style( 'wpbs-style' );
		
	wp_register_style( 'dy_custom', get_bloginfo( 'url' ) . '/?my-custom-content=css', '1.0', 'all' );
	wp_enqueue_style( 'dy_custom' );
    }
}
add_action( 'wp_enqueue_scripts', 'wp_bootstrap_theme_styles' );`

**Remember that yours may look a little different then mine.**

After that function you will want to create this following function.

`add_action( 'parse_request', 'my_custom_wp_request' );
function my_custom_wp_request( $wp ) {
    if (
        !empty( $_GET['my-custom-content'] )
        && $_GET['my-custom-content'] == 'css'
    ) {
        # get theme options
        header( 'Content-Type: text/css' );
        require dirname( __FILE__ ) . '/custom.php';
        exit;
    }
}`

Now your file should look something like this:

`if( !function_exists("wp_bootstrap_theme_styles") ) {  
    function wp_bootstrap_theme_styles() { 
        // This is the compiled css file from LESS - this means you compile the LESS file locally and put it in the appropriate directory if you want to make any changes to the master bootstrap.css.
        wp_register_style( 'wpbs', get_template_directory_uri() . '/library/dist/css/styles.f6413c85.min.css', array(), '1.0', 'all' );
        wp_enqueue_style( 'wpbs' );

        // For child themes
        wp_register_style( 'wpbs-style', get_stylesheet_directory_uri() . '/style.css', array(), '1.0', 'all' );
        wp_enqueue_style( 'wpbs-style' );
		
	wp_register_style( 'dy_custom', get_bloginfo( 'url' ) . '/?my-custom-content=css', '1.0', 'all' );
	wp_enqueue_style( 'dy_custom' );
    }
}
add_action( 'wp_enqueue_scripts', 'wp_bootstrap_theme_styles' );

add_action( 'parse_request', 'my_custom_wp_request' );
function my_custom_wp_request( $wp ) {
    if (
        !empty( $_GET['my-custom-content'] )
        && $_GET['my-custom-content'] == 'css'
    ) {
        # get theme options
        header( 'Content-Type: text/css' );
        require dirname( __FILE__ ) . '/custom.php';
        exit;
    }
}`

**Step 2**

Now that your functions.php file is complete. The only thing left is to create a custom.php file and save it to your root theme. E.g. wp-content/themes/YOURTHEME

Inside your custom.php file all you have to do is code it like a stylesheet and call your smof variables to include them. 

Here is a example:

`.navbar-default{
	background-color:<?php global $smof_data; echo $smof_data['nav_color']; ?>;
}

.navbar-default .navbar-nav>li>a{
	color:<?php global $smof_data; echo $smof_data['nav_font']; ?>;
}

.navbar-default .navbar-nav>.active>a, .navbar-default .navbar-nav>.active>a:hover, .navbar-default .navbar-nav>.active>a:focus {
		color:<?php global $smof_data; echo $smof_data['active_font']; ?>;
		background-color:<?php global $smof_data; echo $smof_data['active_color']; ?>;
}`

 