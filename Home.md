## ブロックプラグインのガイドライン

### <u>タブ</u>



### <u>ブロック一覧表示、ブロックの設定(追加・編集・削除)</u>

#### Permission

ブロックの操作は、全体的にルーム管理者及び編集長までが、設定を許可する。
Controllerに下記を設定する

	public $components = array(
		'NetCommons.Permission' => array(
			'allow' => array(
				'index,'add,edit,delete' => 'block_editable',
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

#### ブロック一覧表示の場合

##### コンポーネントの設定

※Paginatorコンポーネントが必要。

	public $components = array(
		'Paginator',
	);

##### Controllerでブロックデータ取得

	public function index() {
		$this->Paginator->settings = array(
			'Announcement' => array(
				'order' => array('Announcement.id' => 'desc'),
				'conditions' => $this->Announcement->getBlockConditions(array(
					'Announcement.is_latest' => true,
				)),
			)
		);

		$announcements = $this->Paginator->paginate('Announcement');
		if (! $announcements) {
			$this->view = 'Blocks.Blocks/not_found';
			return;
		}
		$this->set('announcements', $announcements);

		$this->request->data['Frame'] = Current::read('Frame');
	}

##### ヘルパーの使用

###### BlockFormHelper::displayFrame()

	<td>
		<?php echo $this->BlockForm->displayFrame('Frame.block_id', $announcement['Block']['id']); ?>
	</td>

#### ブロック設定の場合



### <u>権限設定</u>

