# [Batch Runner](https://corz.org/windows/software/batch-runner/)

<div>
<a name="link-page-download"></a><a href="https://corz.org/windows/software/batch-runner/" title="Click here to go straight to the downloads! And yes, though it is everywhere now, I, Cor designed this logo!"><img src="https://corz.org/windows/software/batch-runner/img/Batch_Runner-Logo_256px.png" alt="Batch Runner icon/logo, in super-large orange-red top-down gradient 256 pixel size PNG! It is a simple stick figure drawn with the such beautiful dimensions that the sense of movement and speed is astonishing, which explains why everyone keeps stealing it for their projects!" /></a>

<h2>Designed for testing, useful for all-sorts!</h2>
<p>Welcome to Batch Runner, the simple program that enables you to run lots of <em>other</em> programs, in one big batch.
</p>
<p>While originally designed for running test suites on in-house applications, Batch Runner proved itself highly useful for all sorts of jobs where you need to run two or more programs one after another, or the same program over and over with different parameters or switches.
</p>
<p>The guys over at FEI (makers of high quality electron microscopes) asked me if I would add some features they wanted for running test suites on their products, and so the first incarnation of Batch Runner Pro was born. Since then, many new features and capabilities have been added, making Batch Runner Pro an extremely powerful and versatile tool for batch testing.
</p>
<p>These days, Batch Runner FREE and Batch Runner Pro are one app: Batch Runner, containing all the features of both for free.
</p>
<p>Intuitive and simple, powerful and reliable - Batch Runner can have your test suite up and running in seconds, and will happily run for weeks and months, longer, effortlessly churning through millions of test commands, collecting and logging results.
</p>
<a name="section-How_it_works"></a>
<div>
</div>

<h2>How does Batch Runner work?</h2>

<p>Batch Runner's operation is extremely simple. The main GUI/window is a list of commands in the current batch, and a few controls for you to switch between different batches, run the batch, and so on..
</p>
<p>Batch jobs are stored in Batch Runner's ini (configuration) file, and can be created, edited and deleted there, or from within the main GUI. You simply select a batch, and which commands you would like to run (all, by default), and then click <code>Run batch!</code>.
</p>
<p>You can configure and store any number of different batch jobs, with any number (well, thousands) of commands within each batch. Commands (program paths, with any optional switches and parameters) run consecutively; when the first completes, Batch Runner starts the next, and so on, until all the selected commands have completed.
</p>
<div>
</div>

<p>A log of each batch is created at the end of the job, recording the name of the batch processed, status of each command; success, fail, exit code, error code, time taken, etc.
<img src="https://corz.org/windows/software/batch-runner/img/Batch_Runner_Main_Batch_Window_Win11.webp" alt="Batch Runner's main GUI, with my test batch selected " title="Batch Runner's main GUI" />
</p>
<p>Click the <code>New command</code> button to add a new command to the current batch. The <code>add new command..</code> dialog appears for you to enter whatever commands and parameters you need, as many as you need.
</p>
<p>You can drag and drop applications, folders, and files onto this dialog to have their paths pasted automatically into the input - building complex commands with switches and optional parameters is quite painless. You can even drag in multiple items (Batch Runner will put spaces between the items, so you don't have to).
<img src="https://corz.org/windows/software/batch-runner/img/Batch_Runner_New_Command.webp" alt="Batch Runner's 'Add New Command' GUI, where you can add commands to the current batch " title="Batch Runner's 'Add New Command' GUI, where you can add commands to the current batch" />
</p>
<p>The command list has a context menu; you can right-click it and do stuff, edit selected commands, delete commands, and so on. Between all these controls, you should be able to do pretty much everything you need.
</p>
<p>Apart from delete batches, that is. To do that, hold down the SHIFT key when Batch Runner is active, and the <code>New batch</code> button will switch to a <code>Delete batch</code> button, which will do exactly that. Careful now.

<img src="https://corz.org/windows/software/batch-runner/img/Batch_Runner_Edit_Command.webp" alt="Batch Runner's 'Edit Command' GUI, where you can edit commands from the current batch " title="Batch Runner's 'Edit Command' GUI, where you can edit commands from the current batch" />
</p>
<p>Note: the edit dialog behaves exactly like the <code>add new command..</code> dialog; you can drag and drop stuff onto it, etc. It also shares the same dimensions and position, so wherever you put one, the other will also be, the next time you use it.
</p>
<a name="section-Pro_features"></a>
<div>
</div>

<h4><em>Pro</em> features..</h4>

<ul>

<li><p>"Pre" and "Post" tests.</p>

<img src="https://corz.org/windows/software/batch-runner/img/Batch-Runner-Pro_Setup-Commands-Tab-HANDY.png" alt="Batch Runner Setup Commands Tab - here we see the ever-useful NirCmd will be emptying the recycle bin before we begin this batch" width="410" />

<p>Batch Runner can run three individual sections of commands, aka. "tasks". A "Setup" section, which runs before the main batch, and a "Wrap-Up" section, which runs after the main batch.
</p>
<p>These three sections each have their own tab which works almost* exactly the same way as the old Batch Runner list, except there are now three of them. <small>(*it now has much more functionality - see below)</small>
</p>
<p>The names of the sections are also configurable.
</p>
</li>
<li><p>Batch Cycling.
</p>
<p>The main batch can be looped. You can set also the overall duration of the main batch. Setting a duration of 0 (zero) instructs Batch Runner to keep cycling the main batch tasks until the user (or some catastrophically failed task) tells it to abort.
</p>
</li>
<li><p>Random Cycling.
</p>
<p>By "random", I mean computer-generated random, which would be pseudo-<wbr>random. You probably don't have the computing power for truly random numbers, if such things can even be actually generated. However, it's "random enough" for our purposes, enabling you to create more realistic test suites.
</p>
<p>NOTE: This even works if you are /not/ cycling the batch, Batch Runner will run through the tasks randomly until every task has been completed ONCE (unless the time runs out in the middle, of course).
</p>
<p>Also note, Batch Runner can disable the randomize and other options so they won't appear in the GUI - this prevents undernerdlings from accidentally altering your batch's randomize and other settings, be they enabled or disabled in the global or per-batch scope..
</p>
</li>
<li><p>Per-Batch Options.
</p>
<p>Most of Batch Runner's preferences have a "master" and "per-batch" setting. New batches, or batches without their own options, inherit the master settings. Any changes you make to these settings when a batch is loaded get stored (and loaded again) along with the batch.
</p>
<p>This happens automatically for the (minimal) GUI preferences (if made available). You can also add any options manually (inside your batch in the ini file), where underlings can't get at them!
</p>
</li>
<li><p>Counters.
</p>
<p>While cycling the main batch, Batch Runner will keep a tally of the total number of times a task has completed, as well as the number of times a task failed (returned a non-zero result). These tallies are updated live in the GUI and log during a batch run. A simple summary of passes/fails/errors is also saved in your log.
</p>
</li>
<li><p>Color-Coded Live Results
</p>
<p>Batch Runner can color-code the main batch display so you can see, at-a- glance which tasks have succeeded, which have failed, which have failed more than once and which, for some reason outside Batch Runner's control, wouldn't run at all. The pre-configured colors are:
</p>
<blockquote>
<div>
<pre>Green:	Success
Red:	Fail
Purple:	Multiple Failures
Pink:	Catastrophic failure (abort condition)
Yellow:	Unable to run command.
</pre>
</div>
</blockquote>

<p>Note, we avoid blue, which can be hard to distinguish from the Windows standard theme selection color.
</p>
<p>These colors can, of course, be configured in your prefs. If you want to use red for everything except success, fine.
</p>
<div>
</div>
<p><img src="https://corz.org/windows/software/batch-runner/img/batch-runner-at-a-glance-color-labels.png" alt="Batch Runner Main Batch, running a set of tests designed to show the various colors" width="469" />
</p>
<div>
</div>
<p><strong>So the list has to now display report colors AND selection colors. Here's how to easily see both..</strong>
</p>
<div>
<p>To view the current selection, simply activate the list. The easiest way to do this, without destroying the actual selection, is to click on the column headers.
</p>
<p>To see the report colors again, simply click outside the list, for example, in the batches drop-down. Deselecting a row (Ctrl+Click) also reveals its report colouring. Note, even in report view, you can quickly deselect an item with a Ctrl-Click.
</p>
<p>Because of this simple functionality, if you are working with selections and click "Run Batch", the list immediately switches to report view so you can watch all the pretty colors.
</p>
<p>You can also instruct Batch Runner to ignore any current selections and always run <em>all</em> the tasks in the batch. Whatever your working style, Batch Runner has an option!
</p>
</div>
</li>
<li><p>Windows Standard List Selection Behaviour.
</p>
<p>You can use standard Windows Crtl+, Shift+ and Ctrl+Shift modifiers to select and deselect commands in the task list.
</p>
</li>
<li><p>Error-Level Actions.
</p>
<p>Batch Runner can respond in two ways to commands returning failure (non-zero) results. Either a) Notify & Log the error and continue (positive return values) or b) Notify & Log the error and abort the batch run immediately (negative return values), move on to wrap-up tasks.
</p>
</li>
<li><p>Exit Code Ranges.
</p>
<p>If Batch Runner has been instructed to abort the main batch on task failure, you can also specify a <em>range</em> of exit codes which cause the abort, e.g. "<code>-100,-50</code>", meaning exit codes from anywhere between <code>-100</code> and <code>-50</code> (inclusive) trigger abort.
</p>
<p>In the above example, tasks failing with an exit code of <code>-1</code> or <code>-2</code> or <code>-49</code> or <code>-101</code>, and so on, would <em>not</em> cause the batch to abort.
</p>
<p>This gives you an even finer-grained control over the Batch Runner's responses
</p>
</li>
<li><p>Live Logging.
</p>
<p>Rather than dump a log file at the end of the entire operation, Batch Runner will update the log with each task, enabling you to keep an eye on the results. Even the current task will be in the log, minus result, of course.
</p>
<p>During long tests with no output, Batch Runner will periodically leave a "mark" in the log; technically, it is a period ".". These periods are removed once the task completes. This is so your file system always considers the log file, "live".
</p>
</li>
<li><p>Log Timestamps.
</p>
<p>Each log entry can be prefixed with a Time-Stamp. You can also configure the separators for this, if you desire.
</p>
<p>Quite a few other aspects of log output are also configurable, as well as more intuitive and easy-to-use, also a lot more information is logged. See your automatically-updated ini file and generated log for more details!
</p>
<p>And don't forget you can use @Tokens in the log name, so you can have Time-Stamped log names, too. Or auto-append existing logs, whatever suits you best.
</p>
</li>
<li><p>Instant Logging
</p>
<p>The View Log menu item will work from the moment a log is created,
so you can easily get to your log from Batch Runner's tray menu. If you select a new batch for which a log already exists, again, the menu item will be available immediately - no need to go fishing about in your file system.
</p>
</li>
<li><p>Configurable executable types.
</p>
<p>You can drag and drop .bat, .com, or whatever you like (as well as regular .exe files, of course) onto Batch Runner's list to automagically add new tasks. Previously you could only drop .exe files. You can use whatever you like when entering commands with the add command dialog.
</p>
</li>
<li><p>Smart Auto-Size Columns.
</p>
<p>Batch Runner does a pretty good job of auto-sizing your columns to fit the content into the GUI, and importantly, keeping them that way when you resize the window. You can also override the size of the counter column and let Batch Runner do the rest, or disable this, and keep your column widths static no matter what you do to the GUI.
</p>
<p>You can drag the columns around (by their headers) to re-arrange them.
</p>
</li>
<li><p>Title Bar Timer.
</p>
<p>This is optional, of course. Batch Runner will update the time, live, for the entire duration of the batch run, even during long tasks.
</p>
</li>
<li><p>New Context Options..
</p>
<p>Duplicate and Rename Batch options added to the Batches Drop-Down.
</p>
<p>Added batch list context menu option to run the currently selected command. Just like running the main batch, you get a color-coded result in the GUI - handy for testing commands. Note, Batch Runner will not attempt to hide the windows of launched processes during a single command run, even if that is the default setting for batches.
</p>
</li>
<li><p>Advanced GUI Controls For Advanced Users..
</p>
<p>A new user, looking to create a new batch will click the "New Batch" button and be presented with a dialog in which to enter a name, <OK> and they are done. Fair enough.
</p>
<p>An advanced user will type the new name directly into the control and <em>then</em> click the "New Batch" button. The new batch is created and displayed instantly, bypassing tedious dialogs altogether.
</p>
<p>Same story for the Rename and Duplicate batch controls. More time-saving features for folk just looking to get the job done!
</p>
</li>
<li><p>New HotKeys:
</p>
<blockquote>
<div>
<pre>&lt;NUMPAD+&gt; = Add new task
&lt;Delete&gt; = Delete the currently selected task(s)
&lt;Enter&gt;  =  Run the current batch
&lt;Pause/Break>  =  Pause/Resume batch run
&lt;Ctrl+A&gt;  =  Selects all tasks in the list
&lt;Ctrl+L&gt;  =  View log file for current batch
&lt;Ctrl+P&gt;  =  Edit preferences (ini)
&lt;NUMPAD-&gt;  =  Abort batch run
</pre>
</div>
</blockquote>
<p>You will probably spot how batch run control is all together at the right hand side of the keyboard. Not being entirely sure how handy this is on Tenkeyless keyboards, I made the keys configurable. Knock yourself out!
</p>
</li>
<li><p>Portable Batches.
</p>
<p>Batch Runner has always had the capability of running in a portable state**. Now, so can your batches! Batch Runner will automagically and transparently transform paths of commands within the batch runner folder (or sub-folder). This  won't interfere with drag and drop commands or clipboard paths but will enable you to distribute entire test suites, Batch Runner included, setup and ready-to-go,
</p>
</li>
<li><p>Run Single Commands.
</p>
<p>You can test individual tasks, simply select the "Run This Command" option from the context menu. Batch Runner will run the command and notify you of its success/fail state.
</p>
</li>
<li><p>INI Everything!
</p>
<p>MANY new options in your ini file, things once hard coded are now preferences, enjoy!
</p>
</li>
<li><p>Task Re-ordering.
</p>
<p>Select "Edit List" from the list's context menu to get a dialog where you can re-order and sort your tasks list.
</p>
</li>
<li><p>More command-line options.
</p>
<p>You can still run and load batches from the command-line. But now you can create them, too. Simply send the name of your new batch on the command line and have it created and loaded, ready to accept new tasks.
</p>
<p>c:\path\to\Batch Runner.exe My-New-Batch
</p>
<p>You can also use this same functionality, as ever, to load existing batches directly into a newly launched Batch Runner GUI.
</p>
</li>
<li><p>Auto-Name Tasks..
</p>
<p>If you have a lot of commands to add, or have no need for names for your tasks, you can enable auto-naming, and let Batch Runner take care of it, dragging and dropping to your heart's content!
</p>
</li>
<li><p>Backward-compatible..
</p>
<p>Batch Runner will update your Batch Runner ini file with all the new preferences and features, leaving your old settings and batches intact.
</p>
<p>Same goes for all future versions of Batch Runner. Your ini is always up to date with the latest goodies, but with all your old preferences.
</p>
</li>
<li><p>Tracing..
</p>
<p>Batch Runner has the ability to <code>trace</code> output from individual commands (aka. tasks, programs) and feed it to a trace file.
</p>
</li>
<li><p>"ShellExecute" Capabilities..
</p>
<p>"<code>shellex</code>" command switch which will run the command using the system's ShellExecute mechanism. You can use this to launch URLs and more, e.g..
</p>
<p><code>shellex|https://corz.org/windows/software/batch-runner/batch-runner-pro.php</code>
</p>
</li>
<li><p>Chain commands..
</p>
<p>You can access the exit code of the previous command with <code>@exitcode</code>, and use it as a parameter in the <em>next</em> command, e.g..
</p>
<p><code>e.g. c:\path\to\app.exe /foo @exitcode</code>
</p>
</li>
<li><p>Batch Runner as command runner..
</p>
<p>Use Batch Runner to run any old command or program, and make use of its built-in logging and trace capabilities.
</p>
</li>
<li><p>Added CLI Switches..
</p>
<p>New "launch" command-line switch you can use to launch a batch in the GUI from the command-line.
</p>
<p>c:\path\to\Batch Runner.exe launch <Batch Name>
</p>
<p>Also "launchdie" which does exactly the same as "launch" except, you guessed it, dies at the end of the batch run (assuming it ends).
</p>
</li>
<li><p>Even <em>more</em> command-line options:
</p>
<p>You can still run and load batches from the command-line. But now you can create them, too. Simply send the name of your new batch on the command line and have it created and loaded, ready to accept new tasks.
</p>
<p>c:\path\to\Batch Runner.exe My-New-Batch
</p>
<p>You can also use this same functionality, as ever, to load existing batches directly into a newly launched Batch Runner GUI.
</p>
<p>When loading or creating batches in the GUI from the command-line, it's usually best to enclose any batch names containing spaces in "quotes", e.g..
</p>
<p>c:\path\to\Batch Runner.exe "My New Batch"
</p>
<p>This isn't necessary when running batches from the command line with "launch", "run" or "launchdie", this would be fine..
</p>
<p>c:\path\to\Batch Runner.exe launch My New Batch
</p>
</li>
<li><p>Auto-Refreshing Log:
</p>
<p>During long tasks, Batch Runner can keep your log file updated, which can be useful when incorporating with other systems. A refresh interval can be set, after which time, Batch Runner will append a simple "." (dot) to the current log line (altering its update time, size and checksum). When the task is complete, these dots are removed and the result takes their place, as if nothing happened.
</p>
</li>
<li><p>Online Version Checking:
</p>
<p>Batch Runner can optionally check for newer versions of itself and optionally direct you to the download page.
</p>
<p>You can also specify the interval between checks, which are performed when Batch Runner quits. The first time it attempts this, it will ask you to specify the interval between checks, in days. If you wish to disable version checking altogether, enter 0. It is nifty, though!
</p>
</li>
<li><p>LOTS of under-the-hood improvements both inside and out.
</p>
<p>If it's possible to anticipate a user behaviour or best option, Batch Runner will. If there is some way to shave seconds off your workflow, Batch Runner will do it.
</p>
<p>For example, if you delete a batch from the batches drop-down, Batch Runner won't simply load the next batch, it will load the <em>previous</em> batch, up to a total of one hundred batch selections being remembered internally. Every little helps!
</p>
<p>I also added a minimize button to the main GUI (it's often easier than heading to the tray!)
</p>
</li>
<li><p>MANY new options in your ini file, things once hard coded are now preferences, enjoy!
</p>
</li>
<li><p>Added a new option to the Batches context menu - "Save As AutoRun", which saves the current batch as a clickable command that will launch Batch Runner with the current batch, run it and then die. You can also select from foreground or background operation.
</p>
</li>
<li><p>Batch Runner will resolve shortcuts (.lnk files) of dropped items.
</p>
</li>
<li><p>For 64 bit Windows.
</p>
</li>
</ul>

<p>All the dialogs remember their size and positions (except minor prompts), and along with a few other preferences, this information is stored in <code>Batch Runner.ini</code>. In there, you can also change some of Batch Runner's behaviours..
</p>
<a name="section-Preferences"></a>
<div>
</div>

<h2>User Preferences</h2>

<p>All Batch Runner's preferences are stored in a standard, plain-text Windows ini file, named <code>Batch Runner.ini</code>. Simply drop it into any decent text editor and edit away. If you mess up, you can delete/rename the file, and Batch Runner will drop a new one into place, automatically.
</p>
<p>Main prefs are stored in the <code>[Batch Runner]</code> section. All other ini sections will be your actual batches.
</p>
<p>You can create and delete batches, as well as add, edit and delete their commands from inside the Batch Runner interface, so there's no real <em>need</em> to edit them in the ini file. But if you prefer that, it's easy enough; the batches are in a very simple format..

The section <code>[name]</code> is the name of the batch, and each preference is one single command in the form, <code>name=command</code>. For example..
</p>
<blockquote>
<div>
<pre><code>[compaction example]
compress reports=compact.exe /C /S I:\work\documents\reports\*.log
uncompress reports=compact.exe /U /S I:\work\documents\reports\*.log
</code></pre>
</div>
</blockquote>

<a name="section-Portable_Use"></a>
<div>
</div>

<h2>Portable operation</h2>

<p>Batch Runner will happily operate in a completely portable state. Basically, if there's an ini file next to Batch Runner, it will use it, and if there's not, it will use the one in your Application Data folder (in your user folder). In other words, if you want portable operation; simply place a <code>Batch Runner.ini</code> file next to <code>Batch Runner.exe</code>.
</p>
<p>You can run multiple instances of Batch Runner, too, even all at once, with completely different settings for each instance.
</p>
<p>To automatically setup a portable installation: Run Batch Runner with the "portable" switch, e.g.
</p>
<p>&nbsp;&nbsp;<code>C:\Program Files\corz\Batch Runner\Batch Runner.exe portable</code>
</p>
<p>Batch Runner will then setup itself to run in portable mode, which basically creates a new ini file in the program's folder and sets that as the logging location.
</p>
<a name="section-Command-line"></a>
<div>
</div>

<h2>Command-line operation</h2>

<p>When launched, Batch runner usually loads the last-used batch and presents a graphic interface for you to work with your batches, but you can override this behaviour on the command-line.
</p>
<p>Batch Runner accepts two (optional) command-line parameter; 1) the special switch: <code>run</code>, which instructs Batch Runner to run the batch immediately without the GUI - you can script and schedule Batch Runner, even run it from <em>inside</em> Batch Runner - think about it; and 2) the <em>name</em> of the batch e.g. to immediately run a batch called "test batch", use..
</p>
<p><code>Batch Runner.exe run test batch</code>
</p>
<p>NOTE: Spaces in batch names are not a problem.
</p>
<p>To immediately run the current (last-used) batch job (stored as <code>current_batch</code> inside <code>Batch Runner.ini</code>), use..
</p>
<p><code>Batch Runner.exe run</code>
</p>
<p>To startup with a different batch (in this example, a batch called "some batch") loaded and ready-to-use, do..
</p>
<p><code>Batch Runner.exe some batch</code>
</p>
<p><small><strong>NOTE..</strong></small>
</p>
<ul>
<li>Setting a batch on the command-line won't affect your <code>current_batch</code> setting, which is only set when you manually select a batch from the batches drop-down.
</li>
<li>If you name one of your batches "<em>run</em> &nbsp;something", don't expect it to be able to load from the command-line!
</li>
</ul>
<a name="section-Examples"></a>
<div>
</div>
<h2>For example..</h2>

<p>As well as creating "test suites", there are many other real-world uses for Batch Runner.
</p>
<p>For example, because many newly-installed applications, have a bad habit of stealing important file associations, I keep windows registry (<code>.reg</code>) files with all my own custom file associations, along with myriad context commands, custom icons, and so on. Every so often I need to merge all four of these (one each for text types, image types, multimedia, and miscelleneous types), and then once complete, run Loki's ever-useful icon rebuilder (also available inside the <a name="link-checksum-disto-extras"></a><a href="https://corz.org/windows/software/checksum/" title="Loki's icon rebuilder, still the best after all these years">checksum</a> distro).
</p>
<p>After <em>lots</em> of practice, and by keeping shortcuts to these reg files in my favourites menu, I can do the whole lot in under five seconds. But with a single Batch Runner shortcut with this command-line (aka. "Target")..
</p>
<p><code>"C:\Program Files\corz\Batch Runner\Batch Runner.exe" run reset file types</code>
</p>
<p>I can do it all with <em>one click</em>, thereby saving ten clicks off my daily RSI allowance. Inside my <code>Batch Runner.ini</code>, is a batch very like this..
</p>
<div>
</div>

<blockquote>
<div>
<pre><code>[reset file types]
image types=C:\WINDOWS\regedit.exe /s "I:\work\custos\reg\context\image types.reg"
miscy types=C:\WINDOWS\regedit.exe /s "I:\work\custos\reg\context\miscy.reg"
multimedia types=C:\WINDOWS\regedit.exe /s "I:\work\custos\reg\context\multimedia.reg"
text types=C:\WINDOWS\regedit.exe /s "I:\work\custos\reg\context\text types.reg"
rebuild icons=C:\Program Files\ui tools\RebuildIcons.exe
</code></pre>
</div>
</blockquote>

<a name="section-.bat_Files"></a>
<div>
</div>

<h2><code>.bat</code> files</h2>

<p>As well as regular programs, you can also add<code>.bat</code> (aka "Windows Batch Files", or "shell scripts") files. These days, most people have their <code>.bat</code> files' default action set to "Edit", preventing the inadvertant execution of malicious scripts. However, this can make it difficult when you actually want to <em>run</em> a <code>.bat</code> file, unattended.
</p>
<p>Using Batch Runner, you simply insert the path to the <code>.bat</code> file, and run the batch like any other; making it a doddle to script and schedule <code>.bat</code> files, even long lists of them, without the need for unsafe default file actions.
</p>
<a name="section-Scheduling"></a>
<div>
</div>

<h2>Scheduling Batch Runs</h2>

<p>It's easy to setup a schedule for a particular batch; Control Panel &gt;&gt; Scheduled Tasks &gt;&gt; Add New Task, browse for Batch Runner, continue to the advanced properties, add your batch, and so on. I find the whole experience painfully unproductive, and prefer to use the command-line. The above example, as a scheduled task, could be setup like so (in a command console/shell/Run Command/etc.)..
</p>
<p><code>schtasks /create /sc daily /tn "daily file types reset" /st 07:00:00 /tr "\"C:\Program Files\corz\Batch Runner\Batch Runner.exe\" run reset file types" /ru USERNAME /rp MyPa5sWw04d</code>
</p>
<p>Note: although extremely likely to be split into two lines or more in your web browser, the entire command must be entered into your console as one single line, replacing "USERNAME" and "MyPa5sWw04d" with your own details, of course. Easier; drop the whole command into a text file, give the file a <code>.cmd</code> extension, and then you can edit and run it whenever you want to set a scheduled task the easy way.
</p>
<a name="section-Itstory"></a>
<div>
</div>
<h2>Itstory..
</h2>
<p><strong>Batch Runner</strong>'s itstory is too lengthy to include here. If you want to know what's been changed, fixed, updated, broken, and so on, check out the <a href="Itstory.txt" title="Batch Runner - Itstory.txt ">itstory</a>
</p>
<div>
</div>
</div>

## While I try to keep this Git repo up-to-date, the latest source can always be found [here](https://corz.org/windows/software/batch-runner/)
