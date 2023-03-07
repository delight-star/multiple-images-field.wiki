# How to display images

Add the following PHP code to the theme template to display image which is set on Multiple Images Field.

```php
if ( function_exists( 'mif_has_image' ) && mif_has_image() ) {
    foreach ( mif_get_attachment_ids() as $attachment_id ) {
        echo wp_get_attachment_image( $attachment_id, 'medium' /* image size */ );
    }
}
```

Add this to display the first image only.

```php
if ( function_exists( 'mif_has_image' ) && mif_has_image() ) {
    echo wp_get_attachment_image( mif_get_first_attachment_id(), 'medium' /* image size */ );
}
```

# 画像の表示方法

Multiple Images Fieldで設定した画像を表示する場合は、下記のコードをテーマテンプレートに記述してください。

```php
if ( function_exists( 'mif_has_image' ) && mif_has_image() ) {
    foreach ( mif_get_attachment_ids() as $attachment_id ) {
        echo wp_get_attachment_image( $attachment_id, 'medium' /* 画像サイズの名前 */ );
    }
}
```

1枚目の画像のみ表示する場合は、下記のコードを記述してください。

```php
if ( function_exists( 'mif_has_image' ) && mif_has_image() ) {
    echo wp_get_attachment_image( mif_get_first_attachment_id(), 'medium' /* 画像サイズの名前 */ );
}
```