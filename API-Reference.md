Value index:
(v) - verified in code
(n) - nominal description
(r) - reviewed but not verified in code

	chroot
	curdir
	daemonize
	date
	difftime
	dir(path) - Returns a directory listing for the string path provided. userdata(name, isdirectory) (r)
	env() - Returns a table of environment variables (r)
	event_queue
            add_dirwatch (path, callback, timeout_in_milliseconds, exit_on_event, add_or_modify_only) (r)
	exit
	fcgi_decode
	fcgi_encode
	getenv
	getpid
	handle() - Returns a file handle. (n)
	limit_nfiles
	loadavg
	log
	mem
		pointer
	mkdir
	mkfifo
	msec
	nprocs
	period
	pid
	random
	realpath
	remove
	rename
	rmdir
	run
	setenv
	spawn
	stat
	statfs
	stderr
	stdin
	stdout
	strerror
	thread
		data_pool
		init
		interrupt_error
		nprocs
		pipe
		run
		runvm
		scheduler
		self
		sleep
		suspend
		switch
		yield
	time
	times
	toint
    xpcall