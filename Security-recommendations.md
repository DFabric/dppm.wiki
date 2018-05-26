# Security recommendations

Create group and user
`useradd -MUrs /sbin/nologin -d / test`

# (e.g. busybox)
```
busybox addgroup -S test
busybox adduser -DHSs /sbin/nologin -h / -g '' test -G test
```

`chown -R test:test myapp`

Recommended system umask: `027` (the user can do everything, the group can only write/read, others nothing)