## Basic Usage

You can get library instance via Hametuha\GapiWP\Loader Class.

## Google Analytics

`Hametuha\GapiWP\Service\Analytics`

You can get instance like this.

```php
/** @var Hametuha\GapiWP\Service\Analytics */
$ga = Hametuha\GapiWP\Loader::analytics();
```

### fetch Method

#### Properties

- string `$from`    DateTime string Y-m-d
- string `$to`      DateTime string Y-m-d
- string `$metrics` Comma separated metrics names to retrieve. You can find reference [here](https://developers.google.com/analytics/devguides/reporting/core/dimsmets).
- array  `$args`    [Query parameter](https://developers.google.com/analytics/devguides/reporting/core/v3/reference) such as filter, sort, max-results and so on.
- string `$view_id` View ID. Don't specify this if you don't need multiple account. Default is the value you saved on WP admin panel.

#### Return

On success, [Google_Service_Analytics_GaData](https://github.com/google/google-api-php-client/blob/master/src/Google/Service/Analytics.php) will return. You can get results from it's `rows` property.  
On failure, [WP_Error](https://codex.wordpress.org/Class_Reference/WP_Error). 

```php
$ga = Hametuha\GapiWP\Loader::analytics();
// Let's get recent top 100 page in last 7 days.
$from = date_i18n('Y-m-d', strtotime('-7 days', current_time('timestamp')));
$to   = date_i18n('Y-m-d', strtotime('-1 day', current_time('timestamp')));
$result = $ga->fetch(date_i18n($from, $to, 'ga:pageviews', array(
    'max-results' => 100,
    'metrics'     => 'ga:pagePath',
    'sort'        => '-ga:pageviews', // Minus means descending order.
));
// Check results
if( is_wp_error($result) ){
    // Ooops!
    die($result->get_error_message());
}else{
    echo '<li>';
    foreach( $result->rows as list($path, $pv) ){
        printf('<li><a href="%s">%sPV</a></li>', home_url($path), number_format($pv));
    }
    echo '</li>';
}
```
