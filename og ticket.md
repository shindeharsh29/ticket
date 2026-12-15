# Event Ticketing on Hyperledger Fabric

A JavaScript Hyperledger Fabric chaincode for creating, reading, updating,
transferring, listing, and deleting event tickets.

> This project demonstrates basic Fabric operations. It does not yet enforce
> event capacity, unique seats, owner-only transfers, cancellation, or
> one-time redemption.

## 1. Requirements

Use Ubuntu in WSL 2 or a Linux system.

Install:

- Docker Engine or Docker Desktop
- Docker Compose plugin
- Git
- Curl
- Node.js 18+ (only needed for local chaincode editing/testing)
- Hyperledger Fabric 2.5 binaries and Docker images

Check Docker:

```bash
docker --version
docker compose version
docker ps
```

If Docker is not running, start Docker Desktop and enable WSL integration.
Native Ubuntu users can start Docker with:

```bash
sudo systemctl start docker
sudo systemctl enable docker
sudo usermod -aG docker $USER
```

Log out and log in again after running `usermod`.

## 2. Get Fabric and the project

Clone the project into `~/fabric-samples`:

```bash
cd ~
git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git fabric-samples
cd ~/fabric-samples
```

Install the Fabric binaries and Docker images by following:

<https://hyperledger-fabric.readthedocs.io/en/latest/install.html>

Alternatively, run Fabric's bootstrap script:

```bash
cd ~
curl -sSLO https://raw.githubusercontent.com/hyperledger/fabric/main/scripts/bootstrap.sh
chmod +x bootstrap.sh
./bootstrap.sh
```

Configure Fabric commands:

```bash
cd ~/fabric-samples
export PATH=$PWD/bin:$PATH
export FABRIC_CFG_PATH=$PWD/config
peer version
```

For a persistent setup, add this to `~/.bashrc`:

```bash
export PATH=$HOME/fabric-samples/bin:$PATH
export FABRIC_CFG_PATH=$HOME/fabric-samples/config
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

```bash
cd ~/fabric-samples/test-network
./network.sh down
./network.sh up createChannel -c ticketchannel -ca
```

Wait for the command to finish and verify Docker containers:

```bash
docker ps
```

You should see containers for `peer0.org1.example.com`,
`peer0.org2.example.com`, `orderer.example.com`, and the certificate
authorities.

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
    -c "$1"
}
```

### Create a ticket

Arguments: `ticketId`, `event`, `owner`, `seat`, `price`

```bash
invoke '{"function":"TicketContract:createTicket","Args":["ticket001","event001","alice","A-1","50"]}'
```

### Read a ticket

```bash
peer chaincode query \
  -C ticketchannel \
  -n ticket \
  -c '{"function":"TicketContract:readTicket","Args":["ticket001"]}'
```

Expected output:

```json
{"docType":"ticket","ticketId":"ticket001","event":"event001","owner":"alice","seat":"A-1","price":"50","status":"ACTIVE"}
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
invoke '{"function":"TicketContract:updateTicket","Args":["ticket001","event001","alice","A-2","60","ACTIVE"]}'
```

### Transfer a ticket

Arguments: `ticketId`, `newOwner`

```bash
invoke '{"function":"TicketContract:transferTicket","Args":["ticket001","bob"]}'
```

### Delete a ticket

```bash
invoke '{"function":"TicketContract:deleteTicket","Args":["ticket001"]}'
```

Confirm the deletion (this query should return a "does not exist" error):

```bash
peer chaincode query \
  -C ticketchannel \
  -n ticket \
  -c '{"function":"TicketContract:readTicket","Args":["ticket001"]}'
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
  "dependencies": {
    "fabric-contract-api": "2.5.0"
  },
  "description": "Ticket chaincode for Hyperledger Fabric"
}
```

## 8. Stop the network

To stop the network and remove its ledger data:

```bash
cd ~/fabric-samples/test-network
./network.sh down
```

Do not stop it until the practical demonstration is complete.

## 9. Troubleshooting

### `permission denied` from Docker

```bash
sudo usermod -aG docker $USER
```

Log out and log in again.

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

### Chaincode deployment fails

```bash
cd ~/fabric-samples/test-network
./network.sh down
./network.sh up createChannel -c ticketchannel -ca
```

Then redeploy the chaincode.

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
