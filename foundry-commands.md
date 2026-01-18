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

### 7.4 生成调用数据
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
