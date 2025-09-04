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

### 安装依赖
1. 安装依赖项，一键脚本和分步脚本
2. 一键脚本：curl --proto '=https' --tlsv1.2 -sSfL https://solana-install.solana.workers.dev | bash
3. 分布安装
   - sudo apt update
   - sudo apt-get install -y build-essential pkg-config libudev-dev llvm libclang-dev protobuf-compiler libssl-dev
   - 安装rust：curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y
   - 安装 Solana CLI：sh -c "$(curl -sSfL https://release.anza.xyz/stable/install)"
   - 设置path环境变量：export PATH="\$HOME/.local/share/solana/install/active_release/bin:\$PATH" 