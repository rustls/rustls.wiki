# Performance measurements

These are all from running `/target/release/examples/bench | ./admin/format-bench` inside a virtualbox debian VM running on a i5-6500 at 3.2GHz.  These figures are per core.

## Initial (2016-09-04)

ciphersuite | direction | speed
---|---|---
`TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256` | recv | 295.14 MB/s
`TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256` | send | 186.35 MB/s
`TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384` | recv | 305.53 MB/s
`TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384` | send | 195.65 MB/s
`TLS_ECDHE_RSA_WITH_CHACHA20_POLY1305_SHA256` | recv | 275.9 MB/s
`TLS_ECDHE_RSA_WITH_CHACHA20_POLY1305_SHA256` | send | 188.56 MB/s

ciphersuite / settings | speed
---|---|---|---|---
`TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256` <br> client, mutual-auth, full | 420.95 handshake/s
`TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256` <br> client, mutual-auth, resumed | 13474.7 handshake/s
`TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256` <br> client, server-auth, full | 1333.04 handshake/s
`TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256` <br> client, server-auth, resumed | 20398.2 handshake/s
`TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256` <br> server, mutual-auth, full | 506.66 handshake/s
`TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256` <br> server, mutual-auth, resumed | 10704.5 handshake/s
`TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256` <br> server, server-auth, full | 599.15 handshake/s
`TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256` <br> server, server-auth, resumed | 12463.2 handshake/s
`TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384` <br> client, mutual-auth, full | 434.38 handshake/s
`TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384` <br> client, mutual-auth, resumed | 12557.1 handshake/s
`TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384` <br> client, server-auth, full | 1353.28 handshake/s
`TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384` <br> client, server-auth, resumed | 19248 handshake/s
`TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384` <br> server, mutual-auth, full | 551.11 handshake/s
`TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384` <br> server, mutual-auth, resumed | 11162.9 handshake/s
`TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384` <br> server, server-auth, full | 616.93 handshake/s
`TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384` <br> server, server-auth, resumed | 11741.8 handshake/s
`TLS_ECDHE_RSA_WITH_CHACHA20_POLY1305_SHA256` <br> client, mutual-auth, full | 450.66 handshake/s
`TLS_ECDHE_RSA_WITH_CHACHA20_POLY1305_SHA256` <br> client, mutual-auth, resumed | 12972.2 handshake/s
`TLS_ECDHE_RSA_WITH_CHACHA20_POLY1305_SHA256` <br> client, server-auth, full | 1375.38 handshake/s
`TLS_ECDHE_RSA_WITH_CHACHA20_POLY1305_SHA256` <br> client, server-auth, resumed | 19363.7 handshake/s
`TLS_ECDHE_RSA_WITH_CHACHA20_POLY1305_SHA256` <br> server, mutual-auth, full | 562.22 handshake/s
`TLS_ECDHE_RSA_WITH_CHACHA20_POLY1305_SHA256` <br> server, mutual-auth, resumed | 11071.5 handshake/s
`TLS_ECDHE_RSA_WITH_CHACHA20_POLY1305_SHA256` <br> server, server-auth, full | 630.15 handshake/s
`TLS_ECDHE_RSA_WITH_CHACHA20_POLY1305_SHA256` <br> server, server-auth, resumed | 12158.3 handshake/s

## After copy reduction work (2016-09-20)

ciphersuite | direction | speed
---|---|---
`TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256` | recv | 826.39 MB/s
`TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256` | send | 261.06 MB/s
`TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384` | recv | 773.09 MB/s
`TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384` | send | 253.82 MB/s
`TLS_ECDHE_RSA_WITH_CHACHA20_POLY1305_SHA256` | recv | 744.46 MB/s
`TLS_ECDHE_RSA_WITH_CHACHA20_POLY1305_SHA256` | send | 263.83 MB/s


ciphersuite / settings | speed
---|---|---|---|---
`TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256` <br> client, mutual-auth, full | 458.83 handshake/s
`TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256` <br> client, mutual-auth, sessionid | 22131.8 handshake/s
`TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256` <br> client, mutual-auth, tickets | 11612.1 handshake/s
`TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256` <br> client, server-auth, full | 1355.32 handshake/s
`TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256` <br> client, server-auth, sessionid | 24899.2 handshake/s
`TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256` <br> client, server-auth, tickets | 22926.3 handshake/s
`TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256` <br> server, mutual-auth, full | 571.62 handshake/s
`TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256` <br> server, mutual-auth, sessionid | 15993.6 handshake/s
`TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256` <br> server, mutual-auth, tickets | 7552.46 handshake/s
`TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256` <br> server, server-auth, full | 617.46 handshake/s
`TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256` <br> server, server-auth, sessionid | 16666.1 handshake/s
`TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256` <br> server, server-auth, tickets | 15381.8 handshake/s
`TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384` <br> client, mutual-auth, full | 453.38 handshake/s
`TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384` <br> client, mutual-auth, sessionid | 20696.1 handshake/s
`TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384` <br> client, mutual-auth, tickets | 11995.2 handshake/s
`TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384` <br> client, server-auth, full | 1339.75 handshake/s
`TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384` <br> client, server-auth, sessionid | 22822 handshake/s
`TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384` <br> client, server-auth, tickets | 21820.4 handshake/s
`TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384` <br> server, mutual-auth, full | 567.41 handshake/s
`TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384` <br> server, mutual-auth, sessionid | 15132.5 handshake/s
`TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384` <br> server, mutual-auth, tickets | 7717.06 handshake/s
`TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384` <br> server, server-auth, full | 612.8 handshake/s
`TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384` <br> server, server-auth, sessionid | 15888.6 handshake/s
`TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384` <br> server, server-auth, tickets | 14920.9 handshake/s
`TLS_ECDHE_RSA_WITH_CHACHA20_POLY1305_SHA256` <br> client, mutual-auth, full | 449.04 handshake/s
`TLS_ECDHE_RSA_WITH_CHACHA20_POLY1305_SHA256` <br> client, mutual-auth, sessionid | 21904.4 handshake/s
`TLS_ECDHE_RSA_WITH_CHACHA20_POLY1305_SHA256` <br> client, mutual-auth, tickets | 11819.4 handshake/s
`TLS_ECDHE_RSA_WITH_CHACHA20_POLY1305_SHA256` <br> client, server-auth, full | 1385.88 handshake/s
`TLS_ECDHE_RSA_WITH_CHACHA20_POLY1305_SHA256` <br> client, server-auth, sessionid | 23662 handshake/s
`TLS_ECDHE_RSA_WITH_CHACHA20_POLY1305_SHA256` <br> client, server-auth, tickets | 22519.2 handshake/s
`TLS_ECDHE_RSA_WITH_CHACHA20_POLY1305_SHA256` <br> server, mutual-auth, full | 561.49 handshake/s
`TLS_ECDHE_RSA_WITH_CHACHA20_POLY1305_SHA256` <br> server, mutual-auth, sessionid | 16009.7 handshake/s
`TLS_ECDHE_RSA_WITH_CHACHA20_POLY1305_SHA256` <br> server, mutual-auth, tickets | 7873.83 handshake/s
`TLS_ECDHE_RSA_WITH_CHACHA20_POLY1305_SHA256` <br> server, server-auth, full | 632.22 handshake/s
`TLS_ECDHE_RSA_WITH_CHACHA20_POLY1305_SHA256` <br> server, server-auth, sessionid | 16268.3 handshake/s
`TLS_ECDHE_RSA_WITH_CHACHA20_POLY1305_SHA256` <br> server, server-auth, tickets | 14801.7 handshake/s

## After send optimisation (2016-09-27)

ciphersuite | direction | speed
---|---|---
`TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256` | recv | 793.99 MB/s
`TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256` | send | 564.13 MB/s
`TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384` | recv | 765.87 MB/s
`TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384` | send | 553.69 MB/s
`TLS_ECDHE_RSA_WITH_CHACHA20_POLY1305_SHA256` | recv | 738.4 MB/s
`TLS_ECDHE_RSA_WITH_CHACHA20_POLY1305_SHA256` | send | 562.51 MB/s

ciphersuite / settings | speed
---|---|---|---|---
`TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256` <br> client, mutual-auth, full | 432.66 handshake/s
`TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256` <br> client, mutual-auth, sessionid | 15642.9 handshake/s
`TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256` <br> client, mutual-auth, tickets | 8162.73 handshake/s
`TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256` <br> client, server-auth, full | 1293.55 handshake/s
`TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256` <br> client, server-auth, sessionid | 14882.7 handshake/s
`TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256` <br> client, server-auth, tickets | 13422.1 handshake/s
`TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256` <br> server, mutual-auth, full | 536.73 handshake/s
`TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256` <br> server, mutual-auth, sessionid | 14441.8 handshake/s
`TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256` <br> server, mutual-auth, tickets | 6909.45 handshake/s
`TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256` <br> server, server-auth, full | 634.81 handshake/s
`TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256` <br> server, server-auth, sessionid | 13467.2 handshake/s
`TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256` <br> server, server-auth, tickets | 13521.1 handshake/s
`TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384` <br> client, mutual-auth, full | 446.96 handshake/s
`TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384` <br> client, mutual-auth, sessionid | 15352.4 handshake/s
`TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384` <br> client, mutual-auth, tickets | 8337.21 handshake/s
`TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384` <br> client, server-auth, full | 1301.82 handshake/s
`TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384` <br> client, server-auth, sessionid | 15857.6 handshake/s
`TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384` <br> client, server-auth, tickets | 12357.6 handshake/s
`TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384` <br> server, mutual-auth, full | 560.84 handshake/s
`TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384` <br> server, mutual-auth, sessionid | 14085.9 handshake/s
`TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384` <br> server, mutual-auth, tickets | 7039.69 handshake/s
`TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384` <br> server, server-auth, full | 637.36 handshake/s
`TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384` <br> server, server-auth, sessionid | 14367.7 handshake/s
`TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384` <br> server, server-auth, tickets | 12554.2 handshake/s
`TLS_ECDHE_RSA_WITH_CHACHA20_POLY1305_SHA256` <br> client, mutual-auth, full | 441.04 handshake/s
`TLS_ECDHE_RSA_WITH_CHACHA20_POLY1305_SHA256` <br> client, mutual-auth, sessionid | 14962 handshake/s
`TLS_ECDHE_RSA_WITH_CHACHA20_POLY1305_SHA256` <br> client, mutual-auth, tickets | 8633.93 handshake/s
`TLS_ECDHE_RSA_WITH_CHACHA20_POLY1305_SHA256` <br> client, server-auth, full | 1320.48 handshake/s
`TLS_ECDHE_RSA_WITH_CHACHA20_POLY1305_SHA256` <br> client, server-auth, sessionid | 16043.4 handshake/s
`TLS_ECDHE_RSA_WITH_CHACHA20_POLY1305_SHA256` <br> client, server-auth, tickets | 13540 handshake/s
`TLS_ECDHE_RSA_WITH_CHACHA20_POLY1305_SHA256` <br> server, mutual-auth, full | 554.03 handshake/s
`TLS_ECDHE_RSA_WITH_CHACHA20_POLY1305_SHA256` <br> server, mutual-auth, sessionid | 14191.8 handshake/s
`TLS_ECDHE_RSA_WITH_CHACHA20_POLY1305_SHA256` <br> server, mutual-auth, tickets | 7330.48 handshake/s
`TLS_ECDHE_RSA_WITH_CHACHA20_POLY1305_SHA256` <br> server, server-auth, full | 642.83 handshake/s
`TLS_ECDHE_RSA_WITH_CHACHA20_POLY1305_SHA256` <br> server, server-auth, sessionid | 14472.3 handshake/s
`TLS_ECDHE_RSA_WITH_CHACHA20_POLY1305_SHA256` <br> server, server-auth, tickets | 13616.8 handshake/s
