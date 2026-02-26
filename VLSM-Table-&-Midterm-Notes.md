# VLSM Table
![alt](https://imgv2-1-f.scribdassets.com/img/document/609018899/original/38a82799c7/1697561702?v=1)


# Midterm notes/examples

Given a network address of `129.170.8.0/22` (mask `255.255.252.0`), split this network into 4 equal-sized subnets.

To this, determine how many bits we need for the subnet ID. For this example, if we took 2 bits from the host ID, it would give us 4 possible values (`00`, `01`, `10`, `11`).

Binary IP: (/24 with subnet ID. we borrow 2 bits from the host ID, moving `/22` -> `/24`)

`Network                  Subnet  Host    `

`10000001 10101010 000010 00      00000000`


First subnet: subnet ID = `00`

`10000001 10101010 00001000 00000000` -> `129.170.8.0/24`

Second subnet: subnet ID = `01`

`10000001 10101010 00001001 00000000` -> `129.170.9.0/24`

...


Given a network address of `129.170.8.0/24` (mask `255.255.255.0`), split this network into 4 equal-sized subnets.

To this, determine how many bits we need for the subnet ID. For this example, if we took 2 bits from the host ID, it would give us 4 possible values (`00`, `01`, `10`, `11`).

Binary IP: (/26 with subnet ID. we borrow 2 bits from the host ID, moving `/24` -> `/26`). Can also use VLSM table and see they increment every `0.0.0.64`.

`Network                    Subnet Host    `

`10000001 10101010 00001000 00     000000 `


First subnet: subnet ID = `00`

`10000001 10101010 00001000 00000000` -> `129.170.8.0/26`

Second subnet: subnet ID = `01`

`10000001 10101010 00001000 01000000` -> `129.170.8.64/26`

Third subnet: subnet ID = `10`

`10000001 10101010 00001000 10000000` -> `129.170.8.128/26`

...

***
