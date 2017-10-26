Welcome to the useful wiki!


#!/bin/ksh93
################################################################################
#                                                                              #
# Script   : installFixPack70.sh                                               #
#                                                                              #
# Author   : Vamsi Kiran Naidu                                                 #
#                                                                              #
# Overview : This script is called at the start of all scripts.                #
#            Reads and checks CFG file.                                        #
#            Sets and exports required environment variables.                  #
#            Contains common script functions.                                 #
#                                                                              #
# Usage    : . installFixPack70.sh LOG_ENV                                     #
#                                                                              #
#                                                                              #
#                                                                              #
#                                                                              #
#Summary:                                                                      #
#                                                                              #
# Date         ID      Description                                             #
# ----         ----    -----------                                             #
#                                                                              #
# 30/11/2016   naiduv  Initial Version                                         #
#                                                                              #
#                                                                              #
################################################################################
function read_logenv_cfg {

        # Function to read the CFG file.
        # This poulates the CFG and DEFAULTS arrays.

        typeset index
        typeset key
        typeset equals
        typeset value

        if [ ! -r $CFG_FILE ]
        then
                error 1001 Cannot access config file $CFG_FILE
        fi


        # Read the config file, extract the key = value pairs
        # store them in the CFG array


        grep -p "^DEFAULTS:" $CFG_FILE | sed "s/#.*//" | grep = | while read key equals value
        do
                DEFAULTS[${key}]="$value"
        done
 # Read profiles names from CFG file
        # Store them in DEFAUL array


        DEFAUL[profile_order]=$(print ${DEFAULTS[profile_list]} | tr "," "\n")

        # Spliting profile name list and dumping into a file

        for index in "${DEFAUL[profile_order]}"
        do
                print $index | tr " " "\n">>temp.txt

        done

        # Read the each profile and take backup of configuration

        while read line
        do
                take_Backup  $line

        done<temp.txt

        # Running slibclean to Removes any currently unused modules in kernel and library memory.
        # prerequisite when using the updateInstaller program as a user other than root.
        # By default, updateInstaller will attempt to run slibclean itself.

        sudo /usr/sbin/slibclean

        # Calling function to take backup of WAS binary installation path.

        binary_backup

        # Preparing response files

        prepare_Responsfile


        # calling function to apply fixpack

        if [ $? -eq 0 ]
        then

                if [ !${DEFAULTS[was_prod_loc]} ]
                then

                        apply_fixpack fixpack_install.txt
                fi

                if [ !${DEFAULTS[http_prod_loc]} ]
                then
apply_fixpack ihs_fixpack_install.txt
                fi

                if [ !${DEFAULTS[plg_prod_loc]} ]
                then

                        apply_fixpack plg_fixpack_install.txt
                fi

        fi

        return
}


function prepare_Responsfile
{
        if [ !${DEFAULTS[updtIns_prod_path]} ]
        then

                echo "-OPT silentInstallLicenseAcceptance="\"true\"  >> /tmp/responsefile.updiinstaller.txt
                echo "-OPT allowNonRootSilentInstall="\"true\"  >> /tmp/responsefile.updiinstaller.txt
                echo "-OPT installLocation="\"${DEFAULTS[update_ins_path]}\" >> /tmp/responsefile.updiinstaller.txt
        fi

        if [ !{$[DEFAULTS[maint_package]} ]
        then
                echo "-W maintenance.package="\"${DEFAULTS[maint_package]}\" >> /tmp/fixpack_install.txt
                echo "-OPT rootUserHasRunSlibcleanCommandSuccessfully="\"true\" >> /tmp/fixpack_install.txt
                echo "-W product.location="\"${DEFAULTS[was_prod_loc]}\" >> /tmp/fixpack_install.txt
                echo "-W update.type="\"install\" >> /tmp/fixpack_install.txt
        fi

        if [ !{$[DEFAULTS[http_prod_loc]} ]
        then
                echo "-W maintenance.package="\"${DEFAULTS[maint_package]}\" >> /tmp/ihs_fixpack_install.txt
                echo "-OPT rootUserHasRunSlibcleanCommandSuccessfully="\"true\" >> /tmp/ihs_fixpack_install.txt
                echo "-W product.location="\"${DEFAULTS[http_prod_loc]}\" >> /tmp/ihs_fixpack_install.txt
                echo "-W update.type="\"install\" >> /tmp/ihs_fixpack_install.txt
        fi

        if [ !{$[DEFAULTS[plg_prod_loc]} ]
        then
                echo "-W maintenance.package="\"${DEFAULTS[maint_package]}\" >> /tmp/plg_fixpack_install.txt
                echo "-OPT rootUserHasRunSlibcleanCommandSuccessfully="\"true\" >> /tmp/plg_fixpack_install.txt
                echo "-W product.location="\"${DEFAULTS[plg_prod_loc]}\" >> /tmp/plg_fixpack_install.txt
                echo "-W update.type="\"install\" >> /tmp/plg_fixpack_install.txt
        fi



return
}


function take_Backup
{
        # Taking profile backup
        # Moving backup file into Nimserver mounted backup path

        print "Inside backup file:"

        if [ !${DEFAULTS[profile_path]} ]
        then

               ${DEFAULTS[profile_path]}/$1/bin/backupConfig.sh

        fi

        if [ $? -eq 0 ]
        then
                /usr/bin/mv WebSphereConfig_$(date +%Y-%m-%d).zip ${DEFAULTS[serverbackup_path]}/$(hostname)_$1-backup.zip
        fi

        return
}


function binary_backup
{
        # Taking backup of WAS software binary files

        if [ !${DEFAULTS[profile_home_path]} ]
        then

        cd ${DEFAULTS[serverbackup_path]}
        /usr/bin/tar cvf $(hostname)_AppServer.tar ${DEFAULTS[binary_ins_path]}/AppServer
        /usr/bin/gzip -f $(hostname)_AppServer.tar

        # Taking backup of all the profiles hosted on this machine.

        /usr/bin/tar cvf $(hostname)_profiles.tar ${DEFAULTS[profile_home_path]}/profiles
        /usr/bin/gzip -f $(hostname)_profiles.tar
        fi


        # taking backup of IBM java policy files.

        cd ${DEFAULTS[java_policy_path]}

        tar cvf ~/JCEpolicyFiles.tar *policy*.jar
 return

}


function apply_fixpack
{
        # Running Update Installer to apply fixpack

        if [ ${DEFAULTS[fixpack_Upgrade]} == `${DEFAULTS[update_ins_path]}/bin/versionInfo.sh | awk ' /Version / {print $2}' | grep -v Directory` ]
        then

               # ${DEFAULTS[update_ins_path]}/update.sh -options /tmp/$1 -silent
                 /opt/IBM/WebSphere/UpdateInstaller/java/jre/bin/java -cp /opt/IBM/WebSphere/UpdateInstaller/update.jar -Xms1024m -Xmx1024m run -options /tmp/$1 -silent

        else
                ${DEFAULTS[updtIns_prod_path]}/install -options /tmp/responsefile.updiinstaller.txt -silent
               # ${DEFAULTS[update_ins_path]}/update.sh -options /tmp/fixpack_install.txt -silent

                /opt/IBM/WebSphere/UpdateInstaller/java/jre/bin/java -cp /opt/IBM/WebSphere/UpdateInstaller/update.jar -Xms1024m -Xmx1024m run -options /tmp/fixpack_install.txt -silent
                if [$? -eq 0 ]
                then
                        ${DEFAULTS[update_ins_path]}/update.sh -options /tmp/$1 -silent
                else
                        print " Update Installer upgrade failed"
                fi
        fi

        # Restore JVM Policy files

        if [ $? -eq 0 ]
        then
                cd ${DEFAULTS[java_policy_path]}
                tar xvf ~/JCEpolicyFiles.tar
        fi
        print "*******************Fixpack has been applied successfully:********************" ${DEFAULTS[update_ins_path]} ${DEFAULTS[responsfile_name]}
        return
}

#### MAIN PROCESSING

if [ $# -ne 1 ]
then
        print -u2 "usage: $0 LOG_ENV"
        exit 1
fi

LOG_ENV=$1

### Define environment variables common for all scripts

if [[ "SCRIPTENV" = "set" ]]

then
        # The script has already been called and the environment is set up
        # So we exit without doing anything.
        exit 0
else
        SCRIPTENV="set"
fi
# Config file arrays
typeset -A DEFAULTS

ps -ef| grep -i java >> ~/runningjavaprocess-$(date +%Y-%m-%d).txt

DEBUG="${DEBUG:-0}"
DEBUG_IND=0
DATE_FORMAT="+%d/%m/%y %T"
HOST=$(uname -n)
BIN_DIR=$(dirname $0)
BIN_DIR=$(cd $BIN_DIR ; pwd )


if [ ! -d "${BIN_DIR}/properties/$LOG_ENV" ]
then
        print -u2 "WAS_ERROR: 9001 Invalid environment name"
        exit 1
fi

CFG_DIR=$(cd ${BIN_DIR}/properties/${LOG_ENV}; pwd)
CFG_FILE=$CFG_DIR/$LOG_ENV.cfg
USER=$(whoami)
SCRIPT=$(basename $0)
ARGS=$@

THREAD="  "
PID=$$
typeset -L PPID=$(ps -p $PID -oppid=)
typeset -L PPIDUSER=$(ps -p $PPID -ouser= | sed "s/ //g")

read_logenv_cfg

rm temp.txt
mv /tmp/fixpack_install.txt fixpack_$(date).log
mv /tmp/responsefile.updiinstaller.txt responsefile.updiinst_$(date).log
mv /tmp/ihs_fixpack_install.txt ihs_fixpack_$(date).log
mv /tmp/plg_fixpack_install.txt plg_fixpack_$(date).log
# Check to see if the config file can be read.
# If not Bail out
if [ ! -d $CFG_DIR ]
then

print -u2 "WAS_ERROR: 9002 Invalid environment name"
fi

if [ ! -r $CFG_FILE ]
then

        print -u2 "WAS_ERROR: 9003 Cannot read configuration from $CFG_FILE"
fi

