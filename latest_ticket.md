# Event Ticketing on Hyperledger Fabric
abdul142004.github.io/Block123
A JavaScript Hyperledger Fabric chaincode for creating, reading, updating,
transferring, listing, and deleting event tickets.

> This project demonstrates basic Fabric operations. It does not yet enforce
> event capacity, unique seats, owner-only transfers, cancellation, or
> one-time redemption.

## 1. Choose your environment

Pick **one** of these. After step 2 every command in this guide is the same
for both, and all of them are run **inside the Ubuntu terminal** (never in
PowerShell or CMD).

| Option | Best for |
|---|---|
| **A. Ubuntu VM** (VirtualBox / VMware / Hyper-V) | A self-contained, snapshot-able lab machine |
| **B. WSL 2 on Windows** | Running Ubuntu directly inside Windows |

### Option A: Ubuntu VM (VirtualBox or VMware)

Recommended VM settings:

- Ubuntu 22.04 LTS or 24.04 LTS (Desktop or Server, 64-bit)
- 4 CPU cores, 8 GB RAM (minimum 4 GB), 40 GB disk
- Network: NAT is fine (internet access is all that is needed)
- Take a snapshot after the base install and again after Section 2 finishes

Install the tools inside the VM:

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y git curl ca-certificates gnupg jq
```

Install Docker Engine and the Compose plugin from Docker's official repository:

```bash
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] \
https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo $VERSION_CODENAME) stable" \
  | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

Start Docker and allow your user to run it without `sudo`:

```bash
sudo systemctl enable --now docker
sudo usermod -aG docker $USER
```

**Log out and log back in** (or reboot the VM), then verify:

```bash
docker --version
docker compose version
docker run --rm hello-world
```

Optional, only if you want to edit/test the chaincode locally (not needed to
deploy it):

```bash
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt install -y nodejs
node --version
```

### Option B: WSL 2 on Windows

**Step 1: install Ubuntu (PowerShell as Administrator, on Windows):**

```powershell
wsl --install -d Ubuntu-22.04
```

Restart Windows if asked, open **Ubuntu 22.04** from the Start menu, and create
your Linux username and password. Confirm it is running as WSL 2:

```powershell
wsl -l -v
```

The `VERSION` column must say `2`. If it says `1`, run:

```powershell
wsl --set-version Ubuntu-22.04 2
wsl --set-default-version 2
```

**Step 2: install the tools (Ubuntu terminal):**

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y git curl ca-certificates gnupg jq
```

**Step 3: get Docker. Choose one:**

*Recommended: Docker Desktop for Windows.*
Install it from <https://www.docker.com/products/docker-desktop/>, then open
**Settings → Resources → WSL integration**, turn on integration for
**Ubuntu-22.04**, and click **Apply & Restart**. Verify inside Ubuntu:

```bash
docker --version
docker compose version
docker ps
```

*Alternative: Docker Engine directly inside WSL (no Docker Desktop).*
Enable systemd first:

```bash
sudo tee /etc/wsl.conf > /dev/null <<'EOF'
[boot]
systemd=true
EOF
```

Then in **PowerShell** run `wsl --shutdown`, reopen Ubuntu, and follow the
Docker Engine install commands from **Option A** above.

**WSL tips:**

- Keep the project in the Linux filesystem (`~/fabric-samples`), **not** under
  `/mnt/c/...`. Docker bind mounts and file permissions are much slower or
  broken on Windows drives.
- Give WSL enough memory by creating `C:\Users\<you>\.wslconfig`:

  ```ini
  [wsl2]
  memory=8GB
  processors=4
  ```

  Then run `wsl --shutdown` in PowerShell and reopen Ubuntu.

### Requirements summary

- Docker Engine or Docker Desktop, plus the Docker Compose plugin
- Git
- Curl
- Node.js 18+ (only needed for local chaincode editing/testing)
- Hyperledger Fabric 2.5 binaries and Docker images (installed in Section 2)

Check Docker:

```bash
docker --version
docker compose version
docker ps
```

If you get `permission denied`, see [Troubleshooting](#9-troubleshooting).

## 2. Get Fabric and the project

Clone the project into `~/fabric-samples`:

```bash
cd ~
git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git fabric-samples
cd ~/fabric-samples
```

Install the Fabric 2.5 binaries and Docker images into that folder using
Fabric's installer script:

```bash
cd ~/fabric-samples
curl -sSLO https://raw.githubusercontent.com/hyperledger/fabric/main/scripts/install-fabric.sh
chmod +x install-fabric.sh
./install-fabric.sh --fabric-version 2.5.9 docker binary
```

This downloads the `bin/` and `config/` folders and pulls the Fabric Docker
images. It can take several minutes. Full instructions:
<https://hyperledger-fabric.readthedocs.io/en/latest/install.html>

Configure Fabric commands:

```bash
cd ~/fabric-samples
export PATH=$PWD/bin:$PATH
export FABRIC_CFG_PATH=$PWD/config
peer version
```

For a persistent setup, add this to `~/.bashrc`:

```bash
echo 'export PATH=$HOME/fabric-samples/bin:$PATH' >> ~/.bashrc
echo 'export FABRIC_CFG_PATH=$HOME/fabric-samples/config' >> ~/.bashrc
source ~/.bashrc
```

Expected project layout:

```text
fabric-samples/
├── bin/
├── config/
├── test-network/
└── ticket-chaincode/
    ├── index.js
    └── package.json
```

## 3. Start the Fabric network

For a first-time setup, create the network and channel:

```bash
cd ~/fabric-samples/test-network
./network.sh up createChannel -c ticketchannel -ca
```

Wait for the command to finish and verify that the peer and orderer
containers are running:

```bash
docker ps --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}'
```

You should see containers for `peer0.org1.example.com`,
`peer0.org2.example.com`, `orderer.example.com`, and the certificate
authorities. If this network already exists, do not run `./network.sh down`
just to restart it: bringing it down removes its containers and ledger data.
See [Troubleshooting](#9-troubleshooting) to restart stopped containers
without redeploying the channel.

## 4. Deploy the ticket chaincode

```bash
cd ~/fabric-samples/test-network
./network.sh deployCC \
  -ccn ticket \
  -ccp ../ticket-chaincode \
  -ccl javascript \
  -c ticketchannel
```

Set the CLI identity to Org1:

```bash
export $(./setOrgEnv.sh Org1 | xargs)
```

This sets `CORE_PEER_*`, `ORDERER_CA`, `PEER0_ORG1_CA`, and `PEER0_ORG2_CA`,
which the commands below use. Confirm it worked:

```bash
echo $ORDERER_CA
echo $CORE_PEER_LOCALMSPID
```

Optional: confirm the chaincode is committed:

```bash
peer lifecycle chaincode querycommitted -C ticketchannel -n ticket
```

## 5. Test the chaincode

To avoid repeating the long invoke command, define a helper function once in
your terminal:

```bash
invoke() {
  peer chaincode invoke \
    -o localhost:7050 \
    --ordererTLSHostnameOverride orderer.example.com \
    --tls \
    --cafile "$ORDERER_CA" \
    -C ticketchannel \
    -n ticket \
    --peerAddresses localhost:7051 \
    --tlsRootCertFiles "$PEER0_ORG1_CA" \
    --peerAddresses localhost:9051 \
    --tlsRootCertFiles "$PEER0_ORG2_CA" \
    -c "$1" \
    --waitForEvent
}
```

Paste the entire function into the same terminal where you set the Org1
environment. Keep the closing `}` at the end of the function; invoke options
such as `--waitForEvent` belong inside the function.

### Create a ticket

Arguments: `ticketId`, `event`, `owner`, `seat`, `price`

```bash
invoke '{"function":"TicketContract:createTicket","Args":["ticket002","event001","alice","A-1","50"]}'
```

Ticket IDs must be unique. If you have already created `ticket001` while
testing, use a different ID or delete that ticket before creating it again.

### Read a ticket

```bash
peer chaincode query \
  -C ticketchannel \
  -n ticket \
  -c '{"function":"TicketContract:readTicket","Args":["ticket002"]}'
```

Expected output:

```json
{"docType":"ticket","ticketId":"ticket002","event":"event001","owner":"alice","seat":"A-1","price":"50","status":"ACTIVE"}
```

### List tickets

```bash
peer chaincode query \
  -C ticketchannel \
  -n ticket \
  -c '{"function":"TicketContract:getAllTickets","Args":[]}'
```

### Update a ticket

Arguments: `ticketId`, `event`, `owner`, `seat`, `price`, `status`

```bash
invoke '{"function":"TicketContract:updateTicket","Args":["ticket002","event001","alice","A-2","60","ACTIVE"]}'
```

### Transfer a ticket

Arguments: `ticketId`, `newOwner`

```bash
invoke '{"function":"TicketContract:transferTicket","Args":["ticket002","bob"]}'
```

### Delete a ticket

```bash
invoke '{"function":"TicketContract:deleteTicket","Args":["ticket002"]}'
```

Confirm the deletion (this query should return a "does not exist" error):

```bash
peer chaincode query \
  -C ticketchannel \
  -n ticket \
  -c '{"function":"TicketContract:readTicket","Args":["ticket002"]}'
```

## 6. Available transactions

| Transaction | Arguments | Purpose |
|---|---|---|
| `createTicket` | ticketId, event, owner, seat, price | Create a ticket |
| `readTicket` | ticketId | Read a ticket |
| `getTicket` | ticketId | Alias for `readTicket` |
| `updateTicket` | ticketId, event, owner, seat, price, status | Update a ticket |
| `transferTicket` | ticketId, newOwner | Transfer ownership |
| `deleteTicket` | ticketId | Delete a ticket |
| `getAllTickets` | none | List tickets |
| `queryAllTickets` | none | Alias for `getAllTickets` |

## 7. Chaincode source

The complete source is in [`index.js`](./index.js).

```javascript
'use strict';

const { Contract } = require('fabric-contract-api');

class TicketContract extends Contract {
    constructor() {
        super('TicketContract');
    }

    async createTicket(ctx, ticketId, event, owner, seat, price) {
        if (!ticketId) throw new Error('ticketId is required');

        const exists = await ctx.stub.getState(ticketId);
        if (exists && exists.length) {
            throw new Error(`Ticket ${ticketId} already exists`);
        }

        const ticket = {
            docType: 'ticket',
            ticketId,
            event: event || '',
            owner: owner || '',
            seat: seat || '',
            price: price || '',
            status: 'ACTIVE'
        };

        await ctx.stub.putState(ticketId, Buffer.from(JSON.stringify(ticket)));
        return JSON.stringify(ticket);
    }

    async readTicket(ctx, ticketId) {
        const bytes = await ctx.stub.getState(ticketId);
        if (!bytes || !bytes.length) {
            throw new Error(`Ticket ${ticketId} does not exist`);
        }
        return bytes.toString();
    }

    async getTicket(ctx, ticketId) {
        return this.readTicket(ctx, ticketId);
    }

    async updateTicket(ctx, ticketId, event, owner, seat, price, status) {
        const bytes = await ctx.stub.getState(ticketId);
        if (!bytes || !bytes.length) {
            throw new Error(`Ticket ${ticketId} does not exist`);
        }

        const ticket = JSON.parse(bytes.toString());
        if (event) ticket.event = event;
        if (owner) ticket.owner = owner;
        if (seat) ticket.seat = seat;
        if (price) ticket.price = price;
        if (status) ticket.status = status;

        await ctx.stub.putState(ticketId, Buffer.from(JSON.stringify(ticket)));
        return JSON.stringify(ticket);
    }

    async transferTicket(ctx, ticketId, newOwner) {
        if (!newOwner) throw new Error('newOwner is required');

        const bytes = await ctx.stub.getState(ticketId);
        if (!bytes || !bytes.length) {
            throw new Error(`Ticket ${ticketId} does not exist`);
        }

        const ticket = JSON.parse(bytes.toString());
        ticket.owner = newOwner;

        await ctx.stub.putState(ticketId, Buffer.from(JSON.stringify(ticket)));
        return JSON.stringify(ticket);
    }

    async deleteTicket(ctx, ticketId) {
        const bytes = await ctx.stub.getState(ticketId);
        if (!bytes || !bytes.length) {
            throw new Error(`Ticket ${ticketId} does not exist`);
        }

        await ctx.stub.deleteState(ticketId);
        return `Ticket ${ticketId} deleted`;
    }

    async getAllTickets(ctx) {
        const iterator = await ctx.stub.getStateByRange('', '');
        const tickets = [];

        try {
            let result = await iterator.next();
            while (!result.done) {
                const record = result.value;
                try {
                    const ticket = JSON.parse(record.value.toString('utf8'));
                    if (ticket.docType === 'ticket') tickets.push(ticket);
                } catch (_) {
                    // Ignore values that are not JSON ticket records.
                }
                result = await iterator.next();
            }
        } finally {
            if (iterator.close) await iterator.close();
        }

        return JSON.stringify(tickets);
    }

    async queryAllTickets(ctx) {
        return this.getAllTickets(ctx);
    }
}

module.exports.contracts = [TicketContract];
```

Dependency configuration in [`package.json`](./package.json):

```json
{
  "name": "ticket-chaincode",
  "version": "1.0.0",
  "main": "index.js",
  "license": "Apache-2.0",
  "scripts": {
    "start": "fabric-chaincode-node start"
  },
  "dependencies": {
    "fabric-contract-api": "~2.5",
    "fabric-shim": "~2.5"
  },
  "description": "Ticket chaincode for Hyperledger Fabric"
}
```

The `start` script and `fabric-shim` dependency are required for the Node.js
chaincode container to launch. Without them, the container exits with
`npm error Missing script: "start"` and invoke requests fail because the peer
cannot launch the chaincode.

## 8. Stop the network

To stop the network and remove its containers and ledger data:

```bash
cd ~/fabric-samples/test-network
./network.sh down
```

Do not stop it until the practical demonstration is complete.

**Shutting down the VM or WSL without deleting data:** do not run
`./network.sh down`. Instead, just power off the VM (or close WSL). Next time,
start Docker and restart the containers as described in the
[`connection refused` troubleshooting entry](#connect-connection-refused-at-localhost7051).

## 9. Troubleshooting

### Quick status check

Run this in a fresh terminal (VM or WSL) to see whether everything is healthy:

```bash
cd ~/fabric-samples/test-network
export PATH="$PWD/../bin:$PATH"
export FABRIC_CFG_PATH="$PWD/../config"
export $(./setOrgEnv.sh Org1 | xargs)

docker ps --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}'
peer channel list
peer lifecycle chaincode querycommitted -C ticketchannel -n ticket
```

You should see the running containers, `ticketchannel` in the channel list,
and the committed `ticket` chaincode.

### `permission denied` from Docker

```bash
sudo usermod -aG docker $USER
```

Log out and log in again (in WSL: run `wsl --shutdown` in PowerShell, then
reopen Ubuntu). To confirm the group was applied, run `groups` and check that
`docker` is listed.

### `Cannot connect to the Docker daemon`

- **Ubuntu VM or WSL with Docker Engine:** `sudo systemctl start docker`
  (in WSL this needs systemd enabled, see Option B).
- **WSL with Docker Desktop:** start Docker Desktop on Windows and make sure
  WSL integration is enabled for your Ubuntu distro.

### `peer: command not found`

```bash
cd ~/fabric-samples
export PATH=$PWD/bin:$PATH
export FABRIC_CFG_PATH=$PWD/config
peer version
```

### `$ORDERER_CA` or `$PEER0_ORG1_CA` is empty

The Org1 environment was not set in this terminal. Run:

```bash
cd ~/fabric-samples/test-network
export $(./setOrgEnv.sh Org1 | xargs)
```

Every new terminal needs this again, and you must re-paste the `invoke`
function too.

### Slow or failing containers in a VM / WSL

Fabric runs several containers at once. If containers keep exiting or the
deploy times out, give the VM or WSL more resources (at least 4 GB RAM, 8 GB
recommended, 4 CPU cores) and retry.

### Chaincode deployment fails

Check that the chaincode package includes the `start` script and both
dependencies shown in [Chaincode source](#7-chaincode-source). After changing
chaincode, deploy the updated package. If version `1.0`, sequence `1` was
already committed, use a higher version and sequence, for example:

```bash
cd ~/fabric-samples/test-network
./network.sh deployCC \
  -c ticketchannel \
  -ccn ticket \
  -ccv 1.1 \
  -ccs 2 \
  -ccl javascript \
  -ccp ../ticket-chaincode
```

For a new network, use the standard deployment command in
[Deploy the ticket chaincode](#4-deploy-the-ticket-chaincode). Do not run
`./network.sh down` as a deployment fix unless you intend to delete the
network's ledger data.

### `connect: connection refused` at `localhost:7051`

The Org1 peer is not listening, usually because its Docker container is
stopped (for example after rebooting the VM or restarting WSL). Check the
network:

```bash
docker ps -a --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}'
```

If the existing peer and orderer containers are stopped, start them without
removing the channel ledger:

```bash
docker start orderer.example.com peer0.org1.example.com peer0.org2.example.com
docker ps --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}'
```

Wait until the containers show `Up`, then retry the invoke. If the containers
do not exist because the network was removed, recreate the network and channel
with the command in [Start the Fabric network](#3-start-the-fabric-network),
then deploy the chaincode again.

### `Can't find any collection named 'tasks'`

This chaincode does not use a private-data collection named `tasks`; it reads
and writes normal ledger state. Run the transaction with the `peer chaincode
invoke` helper in this guide, targeting channel `ticketchannel` and chaincode
`ticket`. If the message persists, it is likely being produced by a different
client, chaincode, or channel.

### `Ticket ... already exists` or `does not exist`

These are expected business-rule errors from the chaincode. Use a new
`ticketId` for `createTicket`, or create the ticket before reading, updating,
transferring, or deleting it.

## 10. Possible improvements

For a stronger practical, add:

- Event creation and capacity checking
- Unique seat checking
- Ticket cancellation and redemption
- Owner and venue-staff identity checks
- A JavaScript Gateway application
- Unit or end-to-end tests
