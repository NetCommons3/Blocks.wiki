## ブロックプラグインのガイドライン

### <u>ブロック一覧表示</u>

#### Permission

ブロックの操作は、全体的にルーム管理者及び編集長までが、設定を許可する。
Controllerに下記を設定する

	public $components = array(
		'NetCommons.Permission' => array(
			'allow' => array(
				'index' => 'block_editable',
			),
		),
	);


### <u>ブロックの設定</u>

#### コンポーネントの設定

ブロックの操作は、全体的にルーム管理者及び編集長までが、設定を許可する。
Controllerに下記を設定する

	public $components = array(
		'NetCommons.Permission' => array(
			'allow' => array(
				'add,edit,delete' => 'block_editable',
			),
		),
	);

#### ヘルパーの設定

	public $helpers = array(
		'Blocks.BlockForm',
	);


### <u>権限設定</u>

