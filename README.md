{
  "dns" : {
    "queryStrategy" : "UseIPv4",
    "servers" : [
      "https:\/\/8.8.8.8\/dns-query",
      "https:\/\/1.1.1.1\/dns-query"
    ],
    "tag" : "dns_inbound"
  },
  "inbounds" : [
    {
      "listen" : "127.0.0.1",
      "port" : 10808,
      "protocol" : "socks",
      "settings" : {
        "auth" : "noauth",
        "udp" : true
      },
      "sniffing" : {
        "destOverride" : [
          "http",
          "tls",
          "quic"
        ],
        "enabled" : true,
        "routeOnly" : false
      },
      "tag" : "socks"
    },
    {
      "listen" : "127.0.0.1",
      "port" : 10809,
      "protocol" : "http",
      "settings" : {
        "allowTransparent" : false
      },
      "sniffing" : {
        "destOverride" : [
          "http",
          "tls",
          "quic"
        ],
        "enabled" : true,
        "routeOnly" : false
      },
      "tag" : "http"
    }
  ],
  "log" : {
    "access" : "\/private\/var\/mobile\/Containers\/Shared\/AppGroup\/8B66B9AF-55A2-4D4E-AA77-D750A2F0BF16\/Library\/Application Support\/Xray\/logs\/access.log",
    "dnsLog" : true,
    "loglevel" : "Warning"
  },
  "outbounds" : [
    {
      "protocol" : "vless",
      "settings" : {
        "vnext" : [
          {
            "address" : "li-n1.gsupport.support",
            "port" : 443,
            "users" : [
              {
                "encryption" : "none",
                "flow" : "xtls-rprx-vision",
                "id" : "7a4248ab-ffa2-4dc2-905a-1318ac4c61d4"
              }
            ]
          }
        ]
      },
      "streamSettings" : {
        "finalmask" : {
          "tcp" : [
            {
              "settings" : {
                "delay" : "0",
                "length" : "10-20",
                "packets" : "tlshello"
              },
              "type" : "fragment"
            }
          ]
        },
        "network" : "tcp",
        "realitySettings" : {
          "fingerprint" : "firefox",
          "publicKey" : "hyOYRfDSIYyqALQt3N2H0RjK8gbV1JvPTkNACC4PJF8",
          "serverName" : "li3.findreplayfoals.com",
          "shortId" : "8718c58d3d51db59"
        },
        "security" : "reality",
        "tcpSettings" : {

        }
      },
      "tag" : "proxy"
    },
    {
      "protocol" : "freedom",
      "tag" : "direct"
    },
    {
      "protocol" : "blackhole",
      "tag" : "block"
    },
    {
      "protocol" : "dns",
      "tag" : "dns-out"
    }
  ],
  "remarks" : "🇱🇹 Литва (YouTube без рекламы)",
  "routing" : {
    "domainMatcher" : "hybrid",
    "domainStrategy" : "IPIfNonMatch",
    "rules" : [
      {
        "outboundTag" : "direct",
        "protocol" : [
          "bittorrent"
        ],
        "type" : "field"
      },
      {
        "domain" : [
          "seasonvar.ru"
        ],
        "outboundTag" : "proxy",
        "type" : "field"
      },
      {
        "inboundTag" : [
          "dns_inbound"
        ],
        "outboundTag" : "proxy",
        "type" : "field"
      },
      {
        "network" : "udp,tcp",
        "outboundTag" : "dns-out",
        "port" : "53",
        "type" : "field"
      },
      {
        "ip" : [
          "10.0.0.0\/8",
          "100.64.0.0\/10",
          "127.0.0.0\/8",
          "172.16.0.0\/12",
          "192.168.0.0\/16",
          "169.254.0.0\/16",
          "224.0.0.0\/4",
          "255.255.255.255",
          "::1\/128",
          "fc00::\/7",
          "fe80::\/10"
        ],
        "outboundTag" : "direct",
        "type" : "field"
      },
      {
        "domain" : [
          "ipinfo.io"
        ],
        "outboundTag" : "direct",
        "type" : "field"
      },
      {
        "domain" : [
          "geosite:category-ru",
          "domain:beeline.tv",
          "domain:2gis.com",
          "domain:2gis.tech",
          "domain:ivi.tv",
          "domain:okko.tv",
          "domain:weeek.net",
          "domain:youdrive.today",
          "domain:okkoapi.tv",
          "domain:wink.am",
          "domain:premier.one",
          "domain:smotreshka.tv",
          "domain:pobeda.aero",
          "domain:2ip.io",
          "domain:appsflyersdk.com",
          "domain:alfabank.com",
          "domain:sber-zvuk.com",
          "domain:selcdn.net",
          "domain:vk.com",
          "domain:targetads.io"
        ],
        "outboundTag" : "direct",
        "type" : "field"
      },
      {
        "network" : "udp",
        "outboundTag" : "block",
        "port" : "443",
        "type" : "field"
      }
    ]
  }
}
