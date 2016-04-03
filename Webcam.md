# Install motion

    $ sudo apt-get install -y motion

# Edit config

    $ sudo emacs /etc/motion/motion.conf

    width 640  # depends on camera device
    height 480  # depends on camera device
    framerate 25  # depends on camera device
    minimum_frame_time 10
    threshold  1500
    output_pictures on
    target_dir /tmp/motion
    stream_localhost off
    ;stream_authentication username:password
    webcontrol_localhost off

    $ sudo emacs /etc/default/motion

    start_motion_daemon=yes
