# koha-plugins

A Perl script for the Koha-community ILS to manage plugins from the CLI. Place it as
    ./koha-plugins

The GUI implementations of Plugin operations are implemented in directory:
    /usr/share/koha/intranet/cgi-bin/plugins/
You can look at example implementations there.

You can run the script with the command:
    $ KOHA_CONF="/etc/koha/sites/production_fng/koha-conf.xml" perl -I/usr/share/koha/lib koha-plugins

The script needs to be able to install, uninstall, disable, enable, upgrade, show details, list details of plugins.

The script needs to follow Koha-development guidelines and could be included in the Koha source code via the Bugzilla process.
Use Koha::Script to bootstrap generic script environment.
Use Koha::Database->dbh for DB access.

The script needs to catch various error states the Koha plugins subsystem generates and produce useful error messages about why the plugins fail.
As there is no subroutine to install a single plugin, you need to implement your own. This subroutine needs to catch the reason why the install might fail/die and show it to the user.
This includes defined Exception classes and generic die errors.

The script needs to log using Koha::Logger about what it is doing.

You can find the Koha source code in the ./Koha/ -directory.

## Batch mode

The script allows defining multiple operations at one go, for example:

  $ koha-plugins --uninstall="plugin1" --install="plugin1" --install="plugin2" --uninstall="plugin3" --disable="plugin4"

And the output needs to be able to differentiate the Ansible-required information about changed/diff/success/failure for each operation.

The output of idempotency reporting is ordered in the same order as the operations and plugins are introduced.

Operations are processed in the order given by the user.
Use Getopt::Long callbacks to implement this.

### Ansible-module integration

Ansible with_items/loop can bundle the items into a list for the Ansible-module if the module supports receiving a list as a parameter.

Using the with_items/loop -clause is important, because we can get individual item reporting of the idempotency of the operation.

The Ansible-module is invoked like so:

  - name: Koha plugins install
    koha-plugins:
      state: installed
      source: "{{item}}"
    with_items:
        - https://github.com/bywatersolutions/dev-koha-plugin-kitchen-sink/releases/download/v2.7.1/koha-plugin-kitchen-sink-v2.7.1.kpz
        - /var/plugins/koha-plugin-self-service-v1.1.1.kpz

  - name: Koha plugins uninstall
    koha-plugins:
      state: removed
      className: "{{item}}"
    with_items:
        - Koha::Plugin::Com::ByWaterSolutions::KitchenSink
        - Koha::Plugin::Fi::Hypernova::BarcodeGenerator

Now the Ansible-module koha-plugins receives the with_items -list as a parameter to the argument 'source' or argument 'className'.

It is not possible to mix operations/states with multiple items.
Only support one state for one set of plugins/items for one module invocation.

## Environment

This script is intended to be ran in an environment where the KOHA_CONF is defined and PERL5LIB includes the Koha source libraries. So you can easily
  use Koha::Plugins::Base;
and get database connections via Koha::Database->dbh().

## Working directory

--working-dir="<path-to-dir>"

Defaults to
  C4::Context->config("tmp_path") + /koha-plugins/-dir
, so we can easily clean it afterwards and not mix it with other temp files.

A directory where the script can write and unarchive .kpz-files, which are later deployed to the C4::Context->config("pluginsdir").

Working directory is cleaned afterwards, unless --no-clean -flag is given.

## File permissions

This script is meant to be ran as the Koha-user and group. Whatever that might be depends on the environment. There is no need to alter file ownerships.

## CLI Argument Parsing and documentation

Use Getopt::Long 'no_ignore_case'

Support short flags and long flags.

use Pod::Usage for documentation.

Catch all CLI parameters to a %params -hash. Do not create individual scalar variables to catch single cli arguments.

Show a warning if using cli arguments which are not supported.

## Output

Output can be:
--format=text   # Default, human-readable (for interactive use)
--format=yaml   # Structured output (for Ansible)
--format=json   # Alternative structured output

Verbosity levels can be incremented using multiple --verbose-flags, for example
  -v, -vv, -vvv

## Exit codes

Exit Codes (standard Unix):

0 = Success (operation completed, may or may not have changed state)
1 = Error (with error message in stderr)
2 = Usage error / invalid arguments

## Idempotency

This script is meant to be integrated to Ansible via Ansible modules. These modules need to know if the operation caused something to change, fail, or if no changes were made.

The output needs to explain what changed, to show a diff.

### Structured Output for Ansible Integration

Output JSON or YAML with these fields:

#### For mutating operations (install, uninstall, upgrade, enable, disable)

changed: true/false      # true if state was modified
diff:                   # Optional: human-readable diff
  before: "version 1.0"
  after: "version 2.0"
message: "Plugin upgraded"  # Human-readable summary
plugin: "Koha::Plugin::Example"
action: "upgrade"

#### For read-only operations (list, show)

changed: false          # Always false for read-only
data: [...]             # The actual output data

#### Example outputs

Install (new plugin):

changed: true
message: "Installed Koha::Plugin::Test version 1.0.0"
plugin: "Koha::Plugin::Test"

Install (already same version):

changed: false
message: "Plugin already at version 1.0.0, no changes made"
plugin: "Koha::Plugin::Test"

List:

changed: false
data:
  - Koha::Plugin::Test
  - Koha::Plugin::Another

Error:

changed: false
error: "Plugin not found: Koha::Plugin::Nonexistent"
exit_code: 1  # Also print this to stderr

## Install

A Koha-plugin can be installed with the --install="<URL or Path or PIPE>" -argument

On error a clear error description needs to be shown. The plugin error might be hidden by the Koha::Plugin -subsystem and it is important to try to show it, instead of hunting log files for it.

The .kpz-archive needs to be unarchived directly to:
  C4::Context->config("pluginsdir")
no subdirectory with the .kpz-filename.

Installation needs to achieve the same thing as the Koha::Plugins::InstallPlugins() and ./Koha/plugins/install_plugins.pl achieves, but for a single given plugin only. There is no method/subroutine for installing a single plugin only.

If installing a plugin version, of which a same version is already installed. Make no changes. Report that the plugin and version already exists.

If installing a plugin version, of a lower version than the one installed, report an error, that downgrading a plugin is not supported.

When the --install is installing an existing plugin with a newer version, trigger the upgrade()-hook. Updates the Koha DB plugin-table for correct metadata/versioning info.

### URL

The parameter can be a URL from where to download the .kpz-file. The .kpz-file is downloaded by default to a system /tmp/-directory, or some other directory which can be given as a cli parameter --working-dir="<path>".

### Path

The parameter can be a filesystem Path to a .kpz-file.

### PIPE

With --install="-" the script listens to the STDIN for a piped stream of a .kpz-file contents. The .kpz-file is saved to the --working-dir, then installed normally as a file.

### Detecting the version from a .kpz

.kpz is typically named with the version tag, and they follow some kind of a naming convention. However that cannot be trusted. We need to check the class-file (eg. Koha::Plugin::Com::ByWaterSolutions::KitchenSink) for the metadata.

The class file is always the .pm-file with the shortest path.

Sometimes the plugin might depend on dependencies that are not available before installing the plugin, but let's not consider that situation now, as the Koha plugin system doesnt enable installing extra dependencies (such as cpan packages or apt packages), and such cases need to be handled off-chain.

The safest way to get the metadata, is to extract the plugin-class, and guess the metadata variable:
0. To do so, the .kpz needs to be extracted to the --working-dir -directory, to it's own subdirectory (named with the .kpz-file's base filename (without the .kpz-ending)), to not confuse it with the other, possibly existing, extracted Koha-plugins. These existing Koha-plugins' main class can be under a shorter path, and cause the newly extracted .kpz to be misidentified.
1. Get the path to the shortest .pm-file.
2. Turn it into a class name
3. push @INC, '<absolute path to the temporary .kpz extraction dir>';
4. require <class name>;
5. Try to access the metadata package variable directly.
    my $version = $Koha::Plugin::Fi::Hypernova::BarcodeGenerator::metadata->{version};
The metadata HASH might also be under the variable $METADATA or $Metadata.

## Uninstall

--uninstall="<plugin-class>"

Probably best to use Koha::Plugins::Handler->delete()

Removes the plugin source code and all remnants from the Koha DB. Also executes the plugin's uninstall() hook.

## Reinstall

--reinstall="<URL or Path or PIPE>"

A helper for --uninstall + --install

## Upgrade

--upgrade="<URL or Path or PIPE>"

Same as install, but fails if the plugin doesn't exist. Doesn't make fresh installs.

## Disable/Enable

--disable/--enable="<plugin-class>"

Koha::Plugins::Base::enable()/disable()

## Show

--show="<regexp-pattern>"

Show info about all the plugins that match the given pattern.
Match the pattern against <plugin-class>.

Show more info about the plugins, such as the plugin name, class name, REST API endpoints, hooks it is bound to, version, release date, author.

Example usages:

--show="."

List all plugins with their extended infos.

--show="Kitchensink"

Show the details for the Kitchensink-plugin.

### REST API endpoint discovery

The plugin has a subroutine/hook to define the REST API endpoint namespace:
    api_namespace()
Then two subroutines/hooks for getting the OpenAPI specs:
    api_routes()
    static_routes()

Load the plugin's OpenAPI schemas gained via the aforementioned subroutines, then show the paths and HTTP methods.

For example:
    GET /contrib/<api_namespace>/catalogue/valuebuilder
    POST /contrib/<api_namespace>/catalogue/valuebuilder

Note: Koha::Plugin -system no longer expects the full OpenAPI spec from the Plugin, but only the paths-component. This is "enshitification", as related types and objects cannot be defined there.

Example here:

Plugin's openapi.json (what is returned from the api_routes()-hook):

{
  "/patrons/{patron_id}/bother": {
    "put": {
...

## List

--list

Simply list the plugin names.

## Test suite

The file needs to include a built-in test suite, which is ran with the --test -flag.
The test suite can be destructive, so it can create new plugins and remove them etc. in a live Koha DB. No need to create a parallel test database.

use Test::More;

You can use the
  URL="https://github.com/bywatersolutions/dev-koha-plugin-kitchen-sink/releases/download/v2.7.1/koha-plugin-kitchen-sink-v2.7.1.kpz"
as the test plugin. This is needed to test installation from a URL, and to test the other install options, <Path> <PIPE>

## Development guidelines

Implement a PluginManager-class (package) which is instantiated and called from the CLI interface. The PluginManager can be a inlined package within the same script file.
PluginManager can be later made a separate Koha-class, for example Koha::Plugins::PluginManager and have REST API enpoints implemented for.

The modification needs to be contained in the script file only. No modification to external files or other Koha source code.

The Koha-plugin cannot be instantiated in any other directory, besides the C4::Context->config('pluginsdir'), as it causes the plugin to crash without error.
So this
    Koha::Plugin::Fi::Hypernova::BarcodeGenerator->new()-get_metadata()->{version};
doesn't work outside the C4::Context->config('pluginsdir')
