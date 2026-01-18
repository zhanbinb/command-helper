# Foundry 常用命令查询手册

## 0. Foundry 安装与更新

### 0.1 安装 Foundry

#### Linux/macOS
```bash
curl -L https://foundry.paradigm.xyz | bash
```
- 通过脚本自动安装 Foundry
- 安装完成后，重启终端或运行 `source ~/.bashrc`（或对应的shell配置文件）

#### Windows
使用 Windows Subsystem for Linux (WSL) 并按照 Linux 安装步骤进行，或使用 Winget：
```powershell
winget install Foundry.Foundry
```

### 0.2 更新 Foundry
```bash
foundryup
```
- 更新 Foundry 到最新版本
- 会同时更新 `forge`、`cast`、`anvil` 和 `chisel`

### 0.3 验证安装
```bash
forge --version
cast --version
anvil --version
```
- 检查各个工具是否安装成功
- 显示当前版本信息

## 1. 项目初始化与管理

### 1.1 初始化新项目
```bash
forge init <project-name>
```
- 创建一个新的 Foundry 项目
- 默认使用最新的 Solidity 版本
- 生成基本的项目结构

### 1.2 安装依赖
```bash
forge install <dependency>
```
- 安装第三方依赖库
- 例如：`forge install OpenZeppelin/openzeppelin-contracts`
- 依赖会被安装到 `lib/` 目录

### 1.3 更新依赖
```bash
forge update
```
- 更新所有已安装的依赖

### 1.4 清理项目
```bash
forge clean
```
- 删除构建文件和缓存
- 清理 `out/` 和 `cache/` 目录

## 2. 编译命令

### 2.1 基本编译
```bash
forge build
```
- 编译项目中的所有合约
- 输出到 `out/` 目录

### 2.2 编译指定合约
```bash
forge build --contracts <path-to-contracts>
```
- 只编译指定路径下的合约

### 2.3 选择 Solidity 版本
```bash
forge build --use <solidity-version>
```
- 使用指定的 Solidity 版本编译
- 例如：`forge build --use 0.8.19`

### 2.4 显示编译信息
```bash
forge build --verbose
```
- 显示详细的编译信息

## 3. 测试命令

### 3.1 运行所有测试
```bash
forge test
```
- 运行项目中的所有测试用例
- 默认只显示失败的测试

### 3.2 运行指定测试
```bash
forge test --match-contract <TestContractName>
```
- 只运行指定合约中的测试

### 3.3 运行包含指定关键词的测试
```bash
forge test --match-test <test-function-name>
```
- 只运行名称包含指定关键词的测试函数

### 3.4 显示详细测试信息
```bash
forge test -vvv
```
- 显示详细的测试输出
- 可以使用 1-5 个 v 来控制详细程度

### 3.5 测试覆盖率
```bash
forge coverage
```
- 生成测试覆盖率报告
- 输出覆盖率统计信息

### 3.6 保存测试覆盖率报告
```bash
forge coverage --report lcov
```
- 生成 LCOV 格式的覆盖率报告
- 可以使用 `genhtml` 转换为 HTML 格式查看

## 4. 部署命令

### 4.1 部署到本地节点
```bash
forge create <ContractName> --private-key <private-key>
```
- 部署合约到本地 Anvil 节点
- 需要先启动 Anvil：`anvil`

### 4.2 部署到指定网络
```bash
forge create <ContractName> --private-key <private-key> --rpc-url <rpc-url>
```
- 部署到指定的远程网络
- 例如：`forge create Counter --private-key $PRIVATE_KEY --rpc-url https://mainnet.infura.io/v3/$INFURA_KEY`

### 4.3 验证合约
```bash
forge verify-contract <contract-address> <ContractName> --chain-id <chain-id> --etherscan-api-key <api-key>
```
- 在 Etherscan 上验证已部署的合约
- 需要 Etherscan API 密钥

## 5. 交互命令

### 5.1 调用合约函数
```bash
cast call <contract-address> "<function-signature>([args])" --rpc-url <rpc-url>
```
- 调用合约的只读函数
- 例如：`cast call 0x... "balanceOf(address)" 0x... --rpc-url <rpc-url>`

### 5.2 发送交易
```bash
cast send <contract-address> "<function-signature>([args])" --private-key <private-key> --rpc-url <rpc-url>
```
- 发送交易调用合约的非只读函数
- 例如：`cast send 0x... "transfer(address,uint256)" 0x... 1000000000000000000 --private-key $PRIVATE_KEY --rpc-url <rpc-url>`

### 5.3 查看账户余额
```bash
cast balance <address> --rpc-url <rpc-url>
```
- 查看指定地址的余额

### 5.4 转换单位
```bash
cast to-wei <amount> [unit]
cast from-wei <amount> [unit]
```
- 单位转换，例如：`cast to-wei 1 ether`

## 6. Anvil 本地节点

### 6.1 启动本地节点
```bash
anvil
```
- 启动本地 Ethereum 测试节点
- 默认监听端口 8545
- 生成 10 个测试账户

### 6.2 启动节点并指定链 ID
```bash
anvil --chain-id <chain-id>
```
- 例如：`anvil --chain-id 1337`

### 6.3 从快照启动
```bash
anvil --fork-url <rpc-url>
```
- 从指定的远程网络快照启动本地节点
- 例如：`anvil --fork-url https://mainnet.infura.io/v3/$INFURA_KEY`

## 7. 其他常用命令

### 7.1 格式化合约
```bash
forge fmt
```
- 格式化 Solidity 合约代码
- 遵循 Foundry 代码风格

### 7.2 检查合约大小
```bash
forge size <ContractName>
```
- 查看合约的字节码大小
- 检查是否超过 EIP-170 限制（24576 字节）

### 7.3 显示项目信息
```bash
forge config
```
- 显示当前项目的配置信息

### 7.4 生成合约文档
```bash
forge doc
forge doc --serve
```

#### 核心命令说明
- `forge doc`：为项目中的 Solidity 合约生成文档，默认输出到 `docs/` 目录
- `forge doc --serve`：生成文档并启动本地服务器查看（默认端口 3000）
- 文档基于合约中的 NatSpec 注释自动生成

#### ⚠️ 重要：NatSpec 注释规范

`forge doc` 生成的文档质量直接取决于合约中的 NatSpec 注释质量。为了生成清晰、完整的文档，请严格遵循以下 NatSpec 注释规范：

##### 基本格式
```solidity
/// @title 合约标题
/// @author 作者名
/// @notice 合约的简短描述（用户可见）
/// @dev 合约的详细开发说明（开发者可见）
contract MyContract {
    /// @notice 函数的简短描述
    /// @dev 函数的详细开发说明
    /// @param param1 参数1的描述
    /// @param param2 参数2的描述
    /// @return 返回值的描述
    function myFunction(uint256 param1, address param2) public returns (bool) {
        // 函数实现
    }
}
```

##### 常用标签说明
- `@title`：合约的标题
- `@author`：合约作者
- `@notice`：面向用户的简短说明（会显示在生成的文档中）
- `@dev`：面向开发者的详细说明（会显示在生成的文档中）
- `@param`：函数参数的描述
- `@return`：函数返回值的描述
- `@inheritdoc`：继承父合约或接口的文档
- `@custom:`：自定义标签

##### 示例：完整的 NatSpec 注释
```solidity
/// @title 简单的代币合约
/// @author 开发者名
/// @notice 这是一个基于 ERC20 标准的简单代币合约
/// @dev 实现了基本的转账、余额查询功能
contract SimpleToken {
    /// @notice 代币名称
    string public name = "Simple Token";
    
    /// @notice 代币符号
    string public symbol = "STK";
    
    /// @notice 小数位数
    uint8 public decimals = 18;
    
    /// @notice 总供应量
    uint256 public totalSupply = 1000000 * 10 ** decimals;
    
    /// @notice 地址到余额的映射
    mapping(address => uint256) public balanceOf;
    
    /// @notice 地址到授权额度的映射
    mapping(address => mapping(address => uint256)) public allowance;
    
    /// @notice 转账事件
    event Transfer(address indexed from, address indexed to, uint256 value);
    
    /// @notice 授权事件
    event Approval(address indexed owner, address indexed spender, uint256 value);
    
    /// @notice 构造函数
    /// @dev 初始化合约并将所有代币分配给部署者
    constructor() {
        balanceOf[msg.sender] = totalSupply;
        emit Transfer(address(0), msg.sender, totalSupply);
    }
    
    /// @notice 转账代币
    /// @dev 将指定数量的代币从调用者地址转移到目标地址
    /// @param to 接收代币的地址
    /// @param value 转账的代币数量
    /// @return 转账是否成功
    function transfer(address to, uint256 value) public returns (bool) {
        require(to != address(0), "Invalid address");
        require(balanceOf[msg.sender] >= value, "Insufficient balance");
        
        balanceOf[msg.sender] -= value;
        balanceOf[to] += value;
        
        emit Transfer(msg.sender, to, value);
        return true;
    }
    
    /// @notice 授权代币
    /// @dev 允许spender从调用者地址转移指定数量的代币
    /// @param spender 被授权的地址
    /// @param value 授权的代币数量
    /// @return 授权是否成功
    function approve(address spender, uint256 value) public returns (bool) {
        allowance[msg.sender][spender] = value;
        emit Approval(msg.sender, spender, value);
        return true;
    }
    
    /// @notice 从授权地址转账代币
    /// @dev 从from地址转移value数量的代币到to地址，前提是已经获得授权
    /// @param from 转出代币的地址
    /// @param to 接收代币的地址
    /// @param value 转账的代币数量
    /// @return 转账是否成功
    function transferFrom(address from, address to, uint256 value) public returns (bool) {
        require(to != address(0), "Invalid address");
        require(balanceOf[from] >= value, "Insufficient balance");
        require(allowance[from][msg.sender] >= value, "Insufficient allowance");
        
        balanceOf[from] -= value;
        balanceOf[to] += value;
        allowance[from][msg.sender] -= value;
        
        emit Transfer(from, to, value);
        return true;
    }
}
```

**提示**：遵循规范的 NatSpec 注释不仅能生成更好的文档，还能提高代码的可读性和可维护性！

#### 常用参数选项
```bash
# 指定输出目录
forge doc --out <output-path>

# 构建 mdbook 文档
forge doc --build

# 启动服务器并在浏览器中打开
forge doc --serve --open

# 指定服务端口
forge doc --serve --port 8080

# 监听文件变化并自动更新文档
forge doc --watch

# 为外部库也生成文档
forge doc --include-libraries
```

#### 参数详解
- `-o, --out <PATH>`：指定文档输出路径，默认为项目根目录下的 `docs/`
- `-b, --build`：从生成的文件构建 `mdbook` 格式的文档
- `-s, --serve`：启动本地服务器提供文档访问
- `--open`：服务启动后自动在浏览器中打开文档
- `--hostname <HOSTNAME>`：指定服务的主机名（默认 localhost）
- `-p, --port <PORT>`：指定服务的端口号（默认 3000）
- `-w, --watch [<PATH>...]`：监听指定文件或目录的变化，自动更新文档
- `--include-libraries`：为项目依赖的外部库也生成文档
- `--root <PATH>`：指定项目根路径（默认为 Git 仓库根目录或当前工作目录）

#### 在 foundry.toml 中配置文档生成

您可以在项目根目录的 `foundry.toml` 文件中配置文档生成的默认选项，这样每次运行 `forge doc` 时都会使用这些配置。

```toml
# 文档生成配置
[default.doc]
# 文档输出目录
out = "docs"

# 文档标题
# title = "My Project"

# 文档主题：light | dark
# theme = "light"

# GitHub 仓库链接
# github = "https://github.com/yourusername/your-repo"

# 是否为外部库生成文档
# include_libraries = true

# 是否自动构建 mdbook
# build = true

# 文档服务器配置
# serve_port = 3000
# serve_hostname = "localhost"
```

配置说明：
- `out`：设置文档的默认输出目录，相当于 `--out` 参数
- `title`：设置文档的标题
- `theme`：设置文档的主题，可选值：`light` 或 `dark`
- `github`：设置 GitHub 仓库链接，会在文档中显示
- `include_libraries`：设置是否默认包含外部库文档，相当于 `--include-libraries` 参数
- `build`：设置是否默认构建 mdbook 文档，相当于 `--build` 参数
- `serve_port`：设置文档服务器的默认端口，相当于 `--port` 参数
- `serve_hostname`：设置文档服务器的默认主机名，相当于 `--hostname` 参数

通过在 `foundry.toml` 中配置这些选项，可以简化日常文档生成命令，无需每次都指定相同的参数。

**注意**：配置格式使用 `[default.doc]` 而非 `[doc]`，这样可以将文档配置与默认配置文件关联起来。

### 7.5 生成调用数据
```bash
cast calldata "<function-signature>([args])" [args]
```
- 生成函数调用的 calldata
- 例如：`cast calldata "transfer(address,uint256)" 0x... 1000000000000000000`

## 8. 配置文件

### 8.1 foundry.toml
Foundry 项目的配置文件，位于项目根目录：

```toml
[default]
src = "src"
tests = "test"
out = "out"
libs = ["lib"]
solc_version = "0.8.19"
solc_optimizer_runs = 200

# 文档生成配置
[default.doc]
out = "docs"        # 输出目录
title = "My Project" # 文档标题
theme = "light"     # 主题: light | dark
github = "https://github.com/yourusername/your-repo" # GitHub链接

[rpc_endpoints]
mainnet = "https://mainnet.infura.io/v3/"
sepolia = "https://sepolia.infura.io/v3/"

[etherscan]
mainnet = "API_KEY"
sepolia = "API_KEY"
```

## 9. 常用快捷键

| 快捷键 | 描述 |
|--------|------|
| `Ctrl + C` | 终止当前命令 |
| `Up/Down` | 浏览命令历史 |
| `Tab` | 自动补全命令和文件路径 |

## 10. 故障排除

### 10.1 编译失败
- 检查 Solidity 版本是否兼容
- 检查依赖是否正确安装
- 检查合约代码是否有语法错误

### 10.2 测试失败
- 使用 `-vvv` 查看详细错误信息
- 检查测试逻辑是否正确
- 检查合约函数是否按预期工作

### 10.3 部署失败
- 检查网络连接
- 检查私钥是否正确
- 检查账户余额是否足够支付 Gas

## 11. 资源链接

- [Foundry 官方文档](https://book.getfoundry.sh/)
- [Foundry GitHub](https://github.com/foundry-rs/foundry)
- [Forge 命令参考](https://book.getfoundry.sh/reference/forge/forge)
- [Cast 命令参考](https://book.getfoundry.sh/reference/cast/cast)
- [Anvil 命令参考](https://book.getfoundry.sh/reference/anvil/anvil)
