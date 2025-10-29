You must :

- `npm install ethers dotenv`
- ABI : EloStorageABI.json
- .env:
```bash
RPC_URL=https://api.avax-test.network/ext/bc/C/rpc
PRIVATE_KEY= <private_key>
CONTRACT_ADDRESS=0xFC62402D776fEF6C4eCA7e9D790651761300ac79
```



Example :

```ts
import { ethers } from "ethers";
import abi from "./EloStorageABI.json" assert { type: "json" };
dotenv.config();


const provider = new ethers.JsonRpcProvider(process.env.RPC_URL);
const wallet = new ethers.Wallet(process.env.PRIVATE_KEY!, provider);
const contract = new ethers.Contract(
  process.env.CONTRACT_ADDRESS!,
  abi,
  wallet
);

// Example : read
const elo = await contract.getElo("pl", 1);
console.log(elo.toString());
```