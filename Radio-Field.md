#Radio Field

To add a radio field to your metabox simply use the `addRadio` method of the metabox object:

    $my_meta =  new AT_Meta_Box($config);
    $my_meta->addRadio('radio_field_id',array('radiokey1'=>'Radio Value1','radiokey2'=>'Radio Value2'),array('name'=> 'My Radio Filed', 'std'=> array('radionkey2')));

### Method arguments:
* ID : field id (string)
* options: array of key => value pairs for radio options (array)
* args: (mixed|array)
	 *      'name' =>  field name/label, (string) optional
	 *  	'desc' =>  field description, (string) optional
	 *  	'std' =>   default value, (string) optional
	 *  	'validate_func' => validate function name, (string) optional
* reapeater: When adding this field to a repeater block set to true (default false)


### Get Field Data:

    $saved_data = get_post_meta($post->ID,'radio_field_id',true);
    echo $saved_data;