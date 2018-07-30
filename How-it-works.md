# How does RubyTools work?
RubyTools is actually a large list of **definitions**:
```ruby
def math(in);
  puts e;
  puts "Successfully stored answer to mathAnswer";
end;
def repeat(rep, code);
  rep.times {code};
end;
```
Wrapped up in a downloader and an installer:
```ruby
def RubyTools;
  puts "Downloading RubyTools Dev1 Commands...";
  def install;
    puts "Installing into current session.";
    def info;
      puts "RubyTools Dev1 Commands by Joey Moore";
      puts "Type 'cmds' for commands.";
    end;
    def cmds;
      puts "Math - math(input) - Performs an equation.";
      puts "Repeat - repeat(repetitions, code) - Repeats specified code a specific number of times.";
    end;
    def math(in);
      puts in;
      puts "Successfully stored answer in mathAnswer";
      mathAnswer = in;
    end;
    def repeat(rep, code);
      rep.times {code};
    end;
    puts "Successfully installed. Type 'info' for info about RubyTools Dev1.";
  end;
  puts "Successfully downloaded RubyTools. Type 'install' to continue.";
end;
```
Shortened to one line:
```ruby
def RubyTools; puts "\nDownloading RubyTools Dev1 Commands..."; def install; puts "\nInstalling into current session."; def info; puts "RubyTools Dev1 Commands by Joey Moore"; puts "\nType 'cmds' for commands."; end; def cmds; puts "Math - math(input) - Performs an equation."; puts "\nRepeat - repeat(repetitions, code) - Repeats specified code a specific number of times."; end; def math(equation); puts equation; puts "\nSuccessfully stored answer in mathAnswer"; mathAnswer = equation; end; def repeat(rep, code); rep.times {code}; end; puts "\nSuccessfully installed. Type 'info' for info about RubyTools Dev1."; end; puts "\nSuccessfully downloaded RubyTools. Type 'install' to continue."; end;
```
For some reason or another, it isn't working. First to fix it becomes a RubyTools Developer and a MineWeb Developer.