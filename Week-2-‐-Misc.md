## Long Commands:

### Lab 3.0: 
`enum4linux -u adrian.peter -p Welcome123 -G -U <YOUR WINDOWS IP ADDRESS> | grep "user\:\[" | cut -d "[" -f 2 | cut -d "]" -f 1`