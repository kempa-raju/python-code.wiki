Welcome to the python-code wiki!

1. subprocess -- Execute the system commands
        import subprocess
        subprocess.call()  -- with commands
2. optparse   -- Adding the optional parse arguments 
        import optparse
        parser = optparse.OptionParser()  -- create the object
        praser.add_option(option,option_alias, data="arg_name",help="help data")
        (options,arguments) = parser.parse_args()
        parser.error("Error description")