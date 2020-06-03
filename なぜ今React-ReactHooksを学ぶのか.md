## SPA概論

![spa](images/spa.png)

## React vs Vue.js
### かつての評価（開発合宿資料より）

![React vs Vue](images/reactvsvue.png)


### 2019年2月 ReactHooks GA(React 16.8)

- 2019年度のフロントエンド業界でバズりまくっていた新API
   - 一時期Qiitaがこればっかりだった気さえする

#### ポイント１：Reactに「手軽さ」をもたらした

- 前述の通り、Reactは中小規模のアプリケーション開発にとっては「重め」なフレームワークであった
    - そのため、より手軽なVue.jsに人気を奪われつつあった
- React Hooksの登場により、中小規模から大規模までスケーラブルなフレームワークに進化
    - classコンポーネントから関数コンポーネントへの移行が大きい
          - 後でライブコーディングでお見せします
    - classコンポーネントは廃止ではなく共存
          - 用途によってかつての重厚なスタイルでの構築も可能
    - 「手軽さ」でVue.jsに引けをとらなくなった
          - Reactの方が歴史が長い分、エコシステム（各種MBaaSとの連携など）が成熟している点も強み
          - なお、Vue.jsもVue3からCompositionAPIというほぼ同じようなコンセプトのAPIをGAにする模様

#### ポイント２:　Flux（Redux, Vuex）というデザインパターンの破壊

- SPAの世界ではほぼ常識となっていたFlux
     - Fluxがデザインパターン名
     - Redux(React)やVuex(Vue.js)はその実装ライブラリ名

- React HooksはそのFluxを「時代遅れ」にする可能性を大いに秘めている
     - ネット上でも「もうFluxは要らない」派と「まだ必要」派で論争中
         - ただしReact HooksのAPIにもuseReducerという両者の共存を意識したAPIもあるため、FaceBookとしては共存させたい？
         - ちなみに筆者は「もう要らない」派
              - あの重厚長大な世界にはもう戻りたくない...
     - 中央集権のFlux vs 地方分権のHooks
         - どちらも「State管理をComponentから分離する」という目的は同じ
             - StoreでStateを集中管理したいFlux
             - Custom Hookで分散管理したいHooks
                    - 筆者的には、Component(部品)という思想には分散管理の方が合っていると思うのです...

#### ポイント3: サードパーティベンダーがComponentではなくCustom Hookを提供できるように
- 従来のReactでは、サードパティベンダー(例えばAWS)が自身のサービスのSDKなどを提供する際、Componentを提供するしかなかった
    - Componentを提供する弊害
        - ユーザーのComponent構成を破壊してしまう
        - 場合によってはCSS構造等に悪影響を与えてしまう
    - AWSのAmplify.jsも未だにこの形
        - 早くHooks対応してくれないものかな。。。

- ComponentではなくCustom Hooksを提供することによりDOMと完全に疎な形でライブラリを提供できる
    - UIとロジックの分離（基本的な概念だがなかなか実現できなかった）
    - 提供されたHookをどのComponentにmountするかはユーザーの自由なので、ユーザーのComponent構造の自由度を損なわない

![Redux and Hooks](images/reduxandhooks.png)
