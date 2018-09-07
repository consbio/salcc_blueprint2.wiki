Launch T3 micro from existing latest AMI.

Good instructions here: https://www.bogotobogo.com/DevOps/AWS/aws_adding_swap_space_to_attached_volume_via_mkswap_and_swapon.php
Create a new 4 GB volume and attach to instance.

On the instance, as `ubuntu` user:
`lsblk` shows `nvme1n1` as the volume

Format swap space:
`sudo mkswap -f /dev/nvme1n1`

Turn on swap:
`sudo swapon /dev/nvme1n1`

Add it to `/etc/fstab` so it sticks around after reboot:
`/dev/nvme1n1    swap    swap    defaults        0 0`

