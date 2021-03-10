## 配置

### 参考资料

<https://code.visualstudio.com/docs/cpp/config-clang-mac>

<https://code.visualstudio.com/docs/cpp/configure-intellisense-crosscompilation>

### 配置步骤

- 打开某文件夹, 在文件夹里会自动创建.vscode路径, 下面有配置文件
- 编译器配置  
  创建一个.cpp文件之后, shift + command + b会编译, 会自动弹出编译器选择下拉框, 选择C/C++ clang++ build active file, 这样在.vscode路径下会多一个task.json的配置文件, 存储着编译器配置
- 自动联想补全配置  
  shift + commnad + p, 找到C/C++: Edit Configurations (UI) , 配置Compiler path为/usr/bin/clang++, 配置IntelliSense mode为macos-clang-x64, (用户可根据实际情况配置), 这样在.vscode下会多一个c_cpp_properties.json的配置文件
以上配置完之后就完成了一个基本的C++开发环境