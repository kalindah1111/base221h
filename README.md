# base221h
0x81b057dD6B2bAA9584aE5f129bAd27415A18D1E7
import time
from collections import defaultdict

import pandas as pd
from web3 import Web3

RPC_URL = "https://mainnet.base.org"

TRANSFER_TOPIC = Web3.keccak(
    text="Transfer(address,address,uint256)"
).hex()

WINDOW_BLOCKS = 50

ZERO = "0x0000000000000000000000000000000000000000"


def decode_address(topic):
    return "0x" + topic.hex()[-40:]


class WalletFeatures:

    def __init__(self):

        self.sent = 0
        self.received = 0

        self.tokens = set()

        self.first_block = None
        self.last_block = None

        self.active_blocks = set()

    def update(self, block, token, direction):

        self.tokens.add(token)

        self.active_blocks.add(block)

        if direction == "IN":
            self.received += 1
        else:
            self.sent += 1

        if self.first_block is None:
            self.first_block = block

        self.last_block = block

    def to_row(self):

        lifetime = 0

        if self.first_block is not None:

            lifetime = (
                self.last_block
                - self.first_block
            )

        return {

            "sent": self.sent,

            "received": self.received,

            "unique_tokens": len(self.tokens),

            "active_blocks": len(
                self.active_blocks
            ),

            "lifetime_blocks": lifetime,

            "activity_ratio": round(

                len(self.active_blocks)
                / max(lifetime, 1),

                4

            )

        }


def main():

    w3 = Web3(
        Web3.HTTPProvider(RPC_URL)
    )

    if not w3.is_connected():
        raise RuntimeError("Cannot connect")

    print("Connected to Base")
    print("Extracting wallet features...\n")

    last_block = w3.eth.block_number

    wallets = defaultdict(
        WalletFeatures
    )

    while True:

        try:

            current_block = w3.eth.block_number

            if current_block >= last_block + WINDOW_BLOCKS:

                logs = w3.eth.get_logs({

                    "fromBlock":
                        current_block - WINDOW_BLOCKS,

                    "toBlock":
                        current_block,

                    "topics":
                        [TRANSFER_TOPIC]

                })

                for log in logs:

                    token = log["address"]

                    block = log["blockNumber"]

                    sender = decode_address(
                        log["topics"][1]
                    )

                    receiver = decode_address(
                        log["topics"][2]
                    )

                    if sender != ZERO:

                        wallets[sender].update(
                            block,
                            token,
                            "OUT"
                        )

                    if receiver != ZERO:

                        wallets[receiver].update(
                            block,
                            token,
                            "IN"
                        )

                rows = []

                for wallet, stats in wallets.items():

                    row = stats.to_row()

                    row["wallet"] = wallet

                    rows.append(row)

                df = pd.DataFrame(rows)

                print("\n===== Wallet Feature Sample =====\n")

                print(df.head(20))

                print(
                    "\nTotal wallets:",
                    len(df)
                )

                last_block = current_block

            time.sleep(3)

        except Exception as e:

            print(e)
            time.sleep(5)


if __name__ == "__main__":
    main()
