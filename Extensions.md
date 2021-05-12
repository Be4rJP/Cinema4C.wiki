## 拡張機能を追加する

拡張機能は別プラグインで実装し、それを登録して録画データから呼び出して使用します

### 拡張機能の実装

拡張機能を実装するにはインターフェースであるPluginBridgeを継承したクラスのインスタンスをCinema4CBridgeから登録する必要があります。
以下に、「say」というコマンドを検知して映像を再生しているプレイヤー全員に「Hello World!」という文字列を表示する拡張機能を実装する例を示します。
* C4CBridge.java(実装クラス)
```Java
public class C4CBridge implements PluginBridge {
    
    @Override
    public void executeCommand(ScenePlayer scenePlayer, String command) {
        if(command.equals("say")){
            for(Player audience : scenePlayer.getAudiences()){
                audience.sendMessage("Hello World!");
            }
        }
    }
}
```

* BridgeManager.java
```Java
public class BridgeManager {
    public static void registerPluginBridge(String name){
        //nameで指定された名前と結び付けて登録します
        Cinema4CBridge.registerPluginBridge(name, new C4CBridge());
    }
}
```

* Parallel.java
```Java
@Override
public void onEnable() {
    if(getServer().getPluginManager().getPlugin("Cinema4C") != null){
        //Cinema4Cがロードされていれば「TestPlugin」という名前で拡張機能を登録する
        BridgeManager.registerPluginBridge("TestPlugin");
    }
}
```

次に録画データを編集して指定したTickで拡張機能を実行できるようにします
以下のように"extensions:"から下を追加します

* test-record.yml
```yaml
version: 1
track-data:
  extensions:
    type: EXTENSIONS
    command:
    - '[60] <TestPlugin>say'
    - '[100] <TestPlugin>say'
```
このデータは再生開始から60Tickと100Tick目で「TestPlugin」という名前で登録した拡張機能のコマンドを実行します。

つまり、60Tickと100Tick目でプレイヤーに「Hello World!」というメッセージが表示されることになります
