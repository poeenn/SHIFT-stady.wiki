SWで変更する設定値のみ記載する。  
その他の機能は使用しないため、デフォルト値とする。

## System > Management > System Information
* System Name  
`L2SW`  
その他デフォルト（空白）

## System > Management > IP Configuration
* Current Network Configuration Protocol  
設定はラジオボタン  
`●Static IP Address 〇Dynamic IP Address(BOOTP) 〇Dynamic IP Address(DHCP)`  
* IP Address  
`192.168.20.253`
* Subnet Mask  
`255.255.255.0`
* Default Gateway  
`空欄(空欄にできなければ192.168.20.254)`
* Management VLAN ID  
`20`

## System > Management > Time > Time Configuration
* Clock Source  
とりあえずローカルにしておく。NTPサーバが必要であれば別途設定する。  
`●Local 〇SNTP`
* Date  
`作業日`
* Time  
`いい感じに合わせる`

## Switching > Ports > Port Configuration
| Port | Description | Port Type | Admin Mode | Port Speed | Physical Status | Link Status | Link Trap | Maximum Frame Size(1518 to 9216) | MAC Address | PortList Bit Offset | ifindex |
|------|-------------|-----------|------------|------------|-----------------|-------------|-----------|----------------------------------|-------------|---------------------|---------|
| g1   |             |           | Enable     | Auto       |                 |             | Enable    | 1518                             | XXXX        | 1                   | 1       |
| g2   |             |           | Enable     | Auto       |                 |             | Enable    | 1518                             | XXXX        | 2                   | 2       |
| g3   |             |           | Enable     | Auto       |                 |             | Enable    | 1518                             | XXXX        | 3                   | 3       |
| g4   |             |           | Enable     | Auto       |                 |             | Enable    | 1518                             | XXXX        | 4                   | 4       |
| g5   |             |           | Enable     | Auto       |                 |             | Enable    | 1518                             | XXXX        | 5                   | 5       |
| g6   |             |           | Enable     | Auto       |                 |             | Enable    | 1518                             | XXXX        | 6                   | 6       |
| g7   |             |           | Enable     | Auto       |                 |             | Enable    | 1518                             | XXXX        | 7                   | 7       |
| g8   |             |           | Enable     | Auto       |                 |             | Enable    | 1518                             | XXXX        | 8                   | 8       |
| g9   |             |           | Enable     | Auto       |                 |             | Enable    | 1518                             | XXXX        | 9                   | 9       |
| g10  |             |           | Enable     | Auto       |                 |             | Enable    | 1518                             | XXXX        | 10                  | 10      |
| g11  |             |           | disable    | Auto       |                 |             | Enable    | 1518                             | XXXX        | 11                  | 11      |
| g12  |             |           | disable    | Auto       |                 |             | Enable    | 1518                             | XXXX        | 12                  | 12      |
| g13  |             |           | disable    | Auto       |                 |             | Enable    | 1518                             | XXXX        | 13                  | 13      |
| g14  |             |           | disable    | Auto       |                 |             | Enable    | 1518                             | XXXX        | 14                  | 14      |
| g15  |             |           | disable    | Auto       |                 |             | Enable    | 1518                             | XXXX        | 15                  | 15      |
| g16  |             |           | disable    | Auto       |                 |             | Enable    | 1518                             | XXXX        | 16                  | 16      |

## Switching > VLAN > Basic > VLAN Configuration
VLANID 1,2,3はデフォルトで設定されている。削除不可。  

| VLAN ID | VLAN Name  | VLAN Type  |
|---------|------------|------------|
| 1       | Default    | Default    |
| 2       | Auto VoIP  | AUTO VoIP  |
| 3       | Auto-Video | Auto-Video |
| 10      | internal   | Static     |
| 20      | external   | Static     |

## Switching > VLAN > Advanced > VLAN Membership
以下の通り設定(VLAN選んでTにする)
* VLAN1（デフォルト値） : 11-16  
* VLAN10 : 1-5  
* VLAN20 : 6-10  
