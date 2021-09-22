powershell notes:

- development:

    - VS Code is fine
    - can try PowerShell ISE (https://www.varonis.com/blog/windows-powershell-tutorials/)

- basics:

    - https://www.varonis.com/blog/windows-powershell-tutorials/
    - 

- running powershell scripts: https://adamtheautomator.com/run-powershell-script/
- parameters:

    - basics: https://jmmv.dev/2020/10/powershell-cmdlet-params.html
    - parameters must be first in script.
    - I can't get defaults to work... so set defaults later.
    - types of parameters: https://docs.microsoft.com/en-us/powershell/scripting/developer/cmdlet/types-of-cmdlet-parameters?view=powershell-7.1
    - Example:

            #==============================================================================#
            # parameters - must be at top of script (no code between top and "Param").
            #==============================================================================#

            #[CmdletBinding()]
            Param(
                [Parameter(HelpMessage="Turn on debug messages.")]
                [switch]$DebugFlag,
                [Parameter(HelpMessage="Clean up after a test run.")]
                [switch] $CleanupFlag,
                [Parameter(HelpMessage="The path where you want output file stored.")]
                [string] $OutputFile
            )

            # store parameters in expected variables
            $start_date_time_stamp = Get-Date -UFormat "%Y-%m-%d_%H-%M-%S"
            $debug_flag = $DebugFlag
            $cleanup_flag = $CleanupFlag
            if ( $OutputFile )
            {
                $output_file_path = $OutputFile
            }
            else
            {
                $output_file_path = ".\${start_date_time_stamp}-logging_test.tsv"
            }

            Write-Host "params: debug_flag = ${debug_flag}; cleanup_flag = ${cleanup_flag}; output_file_path = ${output_file_path}"

- operators: https://ss64.com/ps/syntax-operators.html
- special characters: https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_special_characters?view=powershell-7.1
- variables:

    - https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_variables?view=powershell-7.1
    - PowerShell string interpolation syntax

        - variable reference syntax is just like bash: ${var_name}
        - https://stackoverflow.com/questions/60323111/powershell-string-interpolation-syntax
        
    - check for empty:
    
        - https://stackoverflow.com/questions/3159949/in-powershell-how-do-i-test-whether-or-not-a-specific-variable-exists-in-global
        - https://mcpmag.com/articles/2015/12/14/test-variables-in-powershell.aspx
        - https://thinkpowershell.com/test-powershell-variable-for-null-empty-string-and-white-space/
        - Example (Get-Variable):
        
                if ( -not ( Get-Variable 'ok_to_process' -Scope 'Global' -ErrorAction 'Ignore') )
                {
                    $ok_to_process = $true
                }

    - Variable Contexts/Scopes:
    
        - Global
        - Local
        - Script - this is variables declared in the body of a powershell script (global to the script, but not "Global").
        
            - In a function, to reference a variable declared outside the function's scope, add the scope to the beginning of the variable name, separated by a colon. Example:
            
                    # not OK to process
                    function add_error( $message_IN )
                    {
                        # declare variables

                        # not OK to process
                        $Script:ok_to_process = $false

                        # store error message
                        if ( $Script:error_message -ne $null )
                        {
                            $Script:error_message = "$Script:error_message`n${message_in}"
                        }
                        else
                        {
                            $Script:error_message = "${message_in}"
                        }

                        # DEBUG
                        if ( $Script:debug_flag -eq $true )
                        {
                            # output message
                            Write-Host "Error added ( ok_to_process = $Script:ok_to_process ): ${message_in}"
                            Write-Host "error_message:`n${Script:error_message_OUT}"
                        }

                    } #-- END function add_error() --#
                    
            - Notes:
            
                - https://stackoverflow.com/questions/46916606/powershell-persist-variable-outside-of-function
                - https://stackoverflow.com/questions/12535419/setting-a-global-powershell-variable-from-a-function-where-the-global-variable-n
                
                    
- $null:

    - https://docs.microsoft.com/en-us/powershell/scripting/learn/deep-dives/everything-about-null?view=powershell-7.1

- dates:

    - Get-Date (like unix "time"): https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/get-date?view=powershell-7.1
    - Example with unix-style format string:

            Get-Date -UFormat "%Y-%m-%d_%H-%M-%S"  # 2021-09-22_10-41-12

    - Example with built-in ISO-8601 format:

            Get-Date -Format "o"  # 2017-08-15T12:10:34.4443084+03:00

        - from https://stackoverflow.com/questions/45689471/windows-iso-8601-timestamp

- Naming conventions:

    - https://docs.microsoft.com/en-us/dotnet/standard/design-guidelines/capitalization-conventions
    - https://poshcode.gitbook.io/powershell-practice-and-style/style-guide/code-layout-and-formatting
    - https://poshcode.gitbook.io/powershell-practice-and-style/style-guide/naming-conventions

- SID is unique ID for user.
- get SID of user:

    - https://www.optimizationcore.com/scripting/ways-get-current-logged-user-powershell/
    - https://stackoverflow.com/questions/2085744/how-do-i-get-the-current-username-in-windows-powershell

    - Example with WHOAMI command:

            # get current user SID and username
            $user_info = WHOAMI /USER /FO CSV /NH
            $user_info_items = $user_info.Split( "," )
            $user_username = $user_info_items[ 0 ].Replace( "`"", "" )
            $user_sid = $user_info_items[ 1 ].Replace( "`"", "" )   
            Write-Host "running as SID: $user_sid; username: $user_username ( user info: $user_info )"

    - Example with [System.Security.Principal.WindowsIdentity]:
    
            $user_info = [System.Security.Principal.WindowsIdentity]::GetCurrent()
            $user_username = $user_info.Name
            $user_sid = $user_info.User.Value
            Write-Host "running as SID: $user_sid; username: $user_username ( user info: $user_info )"

- functions:

    - https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_functions?view=powershell-7.1
    - https://docs.microsoft.com/en-us/powershell/scripting/learn/ps101/09-functions?view=powershell-7.1
    - function return:
    
        - https://theitbros.com/powershell-function-return/
        - https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_return?view=powershell-7.1
        

arrays

- about arrays: https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_arrays?view=powershell-7.1
- arrays deep dive: https://docs.microsoft.com/en-us/powershell/scripting/learn/deep-dives/everything-about-arrays?view=powershell-7.1
- more info: https://www.varonis.com/blog/powershell-array/

string processing:

- quoting rules: https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_quoting_rules?view=powershell-7.1

    - single-quotes are verbatim, double-quotes are interpreted.

- remove quotes:

    - https://devblogs.microsoft.com/scripting/remove-unwanted-quotation-marks-from-csv-files-by-using-powershell/
    - https://stackoverflow.com/questions/14816571/powershell-remove-or-replace-quote-marks-from-variable
    
- find and replace:

    - "-replace" flag is in here: https://social.technet.microsoft.com/Forums/office/en-US/f991c06a-c18d-48f8-a369-27735a66db05/how-to-remove-newline-carriage-returns-when-outputting-active-directory-username-properties
    - another good link with options: https://devblogs.microsoft.com/scripting/powertip-finding-letters-in-strings-with-powershell/
    - example:
    
            function clean_string( $work_string_in )
            {
                # return reference
                $cleaned_string_out = $null

                # remove tabs and carriage returns.
                $cleaned_string_out = $work_string_in -replace "`t|`r", ""

                # replace newlines with " ==> "
                $cleaned_string_out = $cleaned_string_out -replace "`n", "${Script:newline_replacement}"

                return $cleaned_string_out
            }
            #-- END function clean_string() --#

- parsing strings with delimiters:

    - https://www.mssqltips.com/sqlservertip/5427/parsing-strings-from-delimiters-in-powershell/
    - https://devblogs.microsoft.com/powershell/parsing-text-with-powershell-1-3/
    
- storing result of commands in variables:

    - https://mikefrobbins.com/2014/03/28/powershell-output-the-result-of-a-command-and-assign-it-to-a-variable-in-one-line/
    - https://stackoverflow.com/questions/10072911/store-a-cmdlets-result-value-in-a-variable-in-powershell
    
program control:

- if/then/else

    - https://docs.microsoft.com/en-us/powershell/scripting/learn/deep-dives/everything-about-if?view=powershell-7.1
    - https://adamtheautomator.com/powershell-if-else/