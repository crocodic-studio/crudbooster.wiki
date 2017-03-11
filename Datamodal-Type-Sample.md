`````>true];			`````
			`````$columns[] = ['label'=>'Radio','name'=>'type_radio_enum','type'=>'radio','required'=>true,'dataenum'=>['a','b','c','d']];`````
			`````$columns[] = ['label'=>'Select','name'=>'type_select_enum','type'=>'select','required'=>true,'dataenum'=>['a','b','c','d']];`````
			`````$columns[] = ['label'=>'Select Table','name'=>'type_select_table','type'=>'select','required'=>true,'datatable'=>'category,name'];`````
			`````$columns[] = ['label'=>'Upload File','name'=>'type_upload_file','type'=>'upload','required'=>true,'help'=>'Please upload file only','max'=>'10000','upload_type'=>'file'];`````
			`````$columns[] = ['label'=>'Image','name'=>'type_upload_image','type'=>'upload','required'=>true,'upload_type'=>'image']; `````
			`````$columns[] = ['label'=>'Price','name'=>'price','type'=>'number','required'=>true];`````
			`````$columns[] = ['label'=>'QTY','name'=>'qty','type'=>'number','required'=>true];`````
			`````$columns[] = ['label'=>'Discount','name'=>'discount','type'=>'number','required'=>true];`````
			`````$columns[] = ['label'=>'Sub Total','name'=>'subtotal','type'=>'number','formula'=>"[qty] * [price] - [discount]","readonly"=>true,'required'=>true];	`````
			`````$columns[] = ['label'=>'Catatan','name'=>'catatan','type'=>'textarea','required'=>true];	`````
			`````$this->form[] = ['label'=>'Order Detail','name'=>'order_detail','type'=>'child','columns'=>$columns,'table'=>'orders_detail','foreign_key'=>'orders_id'];`````