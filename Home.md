## ブロックプラグインのガイドライン

### <u>タブ</u>



### <u>ブロック一覧表示、ブロックの設定(追加・編集・削除)</u>

#### Permission

ブロックの操作は、全体的にルーム管理者及び編集長までが、設定を許可する。
Controllerに下記を設定する

	public $components = array(
		'NetCommons.Permission' => array(
			'allow' => array(
				'index,'add,edit,delete'' => 'block_editable',
			),
		),
	);

#### ビヘイビアの設定

	public $actsAs = array(
		'Blocks.Block' => array(
			'name' => 'Bbs.name',
			'loadModels' => array(
				'Like' => 'Likes.Like',
				'Comment' => 'Comments.Comment',
			)
		),
	);

※'name' => 'フィールド名' は、'フィールド名'が更新されたと同時に、blocksテーブルのnameフィールドも同時に更新する。<br>
※'loadModels' => array('モデル名') は、ブロックを削除する際に、指定したモデルのデータを削除する。


#### ヘルパーの設定

	public $helpers = array(
		'Blocks.BlockForm',
	);

#### ブロック一覧表示

##### Controllerでブロックデータ取得

	public function index() {
		$this->Paginator->settings = array(
			'Faq' => array(
				'order' => array('Block.id' => 'desc'),
				'conditions' => $this->Faq->getBlockConditions(),
			)
		);

		$faqs = $this->Paginator->paginate('Faq');
		if (! $faqs) {
			$this->view = 'Blocks.Blocks/not_found';
			return;
		}
		$this->set('faqs', $faqs);
		$this->request->data['Frame'] = Current::read('Frame');
	}

#### ヘルパーの設定

	public $helpers = array(
		'Blocks.BlockForm',
	);



### <u>権限設定</u>

