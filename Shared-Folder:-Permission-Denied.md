If you're running Vagrant from a Linux host and attempt to use NFS, you may sometimes run into an error that looks like:

    Error: Failed to set group to '0': Operation not permitted - /var/www

The issue is complex and after having tried a million and one things, a few PuPHPet users have discovered that adding the following to your `Vagrantfile`:

    :linux__nfs_options => ["rw","no_root_squash","no_subtree_check"]

on the same line as:

    config.vm.synced_folder "#{folder['source']}", "#{folder['target']}", id: "#{i}", type: 'nfs'

may solve your issue.