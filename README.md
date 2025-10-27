# solana
## 核心概念
1. 三个网络，mainnet\debnet\testnet，想部署智能合约就是用 devnet
2. 跨程序调用CPI，使用智能合约调用智能合约
3. 代币账户和铸币账户
4. 账户租金
5. 关联代币账户
6. lampors: Sol 的最小单位
7. 优先费
8. 免租
9. 其他：
   - 代码与数据分离
   - 创建Solana令牌有两种方式，推荐使用 mataplex.js
   - solana 有两个权限：冻结权限和增发权限。有部署控制
10. 工具
    - 免费RPC
      - [helius](https://www.helius.dev/)
      - [publicNode](https://solana.publicnode.com/)
    - 幻影钱包 Phantom，谷歌[插件](https://chromewebstore.google.com/detail/phantom/bfnaelmomeimhlpmgjnjophhpkkoljpa?pli=1)
    
## 在线 IDE
1. [solana playground](https://beta.solpg.io/)
2. [学习资料](https://learnblockchain.cn/docs/anchor/quickstart/solpg)
3. [官网文档](https://solana.com/zh/docs)

## 安装依赖
1. 安装依赖项，一键脚本和分步脚本
2. 一键脚本：curl --proto '=https' --tlsv1.2 -sSfL https://solana-install.solana.workers.dev | bash
### 分步安装
1. sudo apt update
2. sudo apt-get install -y build-essential pkg-config libudev-dev llvm libclang-dev protobuf-compiler libssl-dev
3. 安装rust:curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y
            curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
4. 安装 Solana CLI：sh -c "$(curl -sSfL https://release.anza.xyz/stable/install)"
   - 设置path环境变量(不需要设置，wsl 上已经自动将环境变量添加进去了，只需要重启终端生效即可)：
   - export PATH="\$HOME/.local/share/solana/install/active_release/bin:\$PATH" 
   - source ~/.bashrc
   - solana --version
   - 要稍后将 Solana CLI 更新到最新版本，您可以使用以下命令：agave-install update
3. 安装 Anchor CLI：
   - Anchor 版本管理器 (AVM) - 推荐的安装方法
     - 升级rust版本：rustup update
     - cargo install --git https://github.com/coral-xyz/anchor avm --force
     - avm --version
     - 安装anchor: avm install latest
     - 使用anchor:avm use latest
     - 安装指定版本anchor:avm install 0.30.1
     - 使用指定版本anchor：avm use 0.30.1
     - anchor --version
   - 不使用 AVM - 直接从 GitHub 安装 
4. Yarn 安装
   - npm install --global yarn
   - anchor init anchor_project 创建一个anchor项目
   - Rust 测试模板可通过 anchor init --test-template rust 使用

### 创建项目
1. 使用 cargo new rust-hello-world 创建一个rust 项目
2. rust 基础
3. cargo new
4. cargo run
5. cargo build
6. cargo check
7. cargo test
### 文档
https://chainmyway.com/

### 