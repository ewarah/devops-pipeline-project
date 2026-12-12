from flask import Flask, jsonify

app = Flask(__name__)


@app.route("/")
def home():
    return """
    <h1>Trinitech DevOps CI/CD Pipeline1</h1>

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Linux User Management - useradd Command</title>

    <style>
        body {
            font-family: Arial, Helvetica, sans-serif;
            line-height: 1.7;
            background-color: #f4f6f9;
            color: #333;
            margin: 0;
            padding: 20px;
        }

        .container {
            max-width: 1100px;
            margin: auto;
            background-color: #ffffff;
            padding: 35px;
            border-radius: 10px;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
        }

        h1 {
            color: #ffffff;
            background-color: #123458;
            padding: 25px;
            border-radius: 6px;
            text-align: center;
        }

        h2 {
            color: #123458;
            border-bottom: 2px solid #123458;
            padding-bottom: 8px;
            margin-top: 35px;
        }

        h3 {
            color: #245580;
        }

        pre {
            background-color: #1e1e1e;
            color: #7CFC00;
            padding: 18px;
            border-radius: 6px;
            overflow-x: auto;
            font-size: 15px;
        }

        code {
            font-family: Consolas, monospace;
        }

        p code, td code, li code {
            background-color: #edf0f4;
            color: #b42318;
            padding: 3px 6px;
            border-radius: 4px;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            margin: 20px 0;
        }

        th {
            background-color: #123458;
            color: white;
            text-align: left;
            padding: 12px;
        }

        td {
            border: 1px solid #dddddd;
            padding: 12px;
        }

        tr:nth-child(even) {
            background-color: #f2f5f8;
        }

        tr:hover {
            background-color: #e5edf5;
        }

        .note {
            background-color: #e8f2ff;
            border-left: 5px solid #2563eb;
            padding: 15px;
            margin: 20px 0;
        }

        .warning {
            background-color: #fff4df;
            border-left: 5px solid #e69b00;
            padding: 15px;
            margin: 20px 0;
        }

        .exam-tip {
            background-color: #e8f5e9;
            border-left: 5px solid #228b22;
            padding: 20px;
            margin-top: 30px;
        }

        .footer {
            text-align: center;
            margin-top: 40px;
            padding: 20px;
            background-color: #123458;
            color: white;
            border-radius: 6px;
        }

        .table-wrapper {
            overflow-x: auto;
        }
    </style>
</head>

<body>

<div class="container">

    <h1>Linux User Management: useradd</h1>

    <p>
        The <code>useradd</code> command is a Linux system
        administration command used to
        <strong>create a new user account</strong> on a Linux
        operating system such as Red Hat Enterprise Linux (RHEL),
        CentOS, Rocky Linux, AlmaLinux, or Ubuntu.
    </p>

    <div class="note">
        <strong>Administrative Privileges:</strong>
        The useradd command must normally be executed by the
        root user or a user with appropriate sudo privileges.
    </div>

    <h2>1. Command Syntax</h2>

    <pre><code>useradd [options] username</code></pre>

    <h3>Example</h3>

    <pre><code>useradd john</code></pre>

    <p>
        This command creates a new user account called
        <strong>john</strong>.
    </p>

    <h2>2. What Happens When You Execute useradd?</h2>

    <p>
        On a typical RHEL or CentOS system, the useradd command
        performs the following operations:
    </p>

    <ul>
        <li>Creates a user account in <code>/etc/passwd</code>.</li>

        <li>Creates a password entry in <code>/etc/shadow</code>.</li>

        <li>Assigns a unique User ID (UID).</li>

        <li>Assigns a primary Group ID (GID).</li>

        <li>Creates a home directory such as
            <code>/home/john</code>.
        </li>

        <li>Copies default configuration files from
            <code>/etc/skel/</code>.
        </li>

        <li>Assigns a default login shell.</li>
    </ul>

    <div class="note">
        <strong>Note:</strong> These behaviors depend on the
        operating system configuration and the options supplied
        to the useradd command.
    </div>

    <h2>3. Common useradd Options</h2>

    <div class="table-wrapper">
        <table>
            <thead>
                <tr>
                    <th>Option</th>
                    <th>Description</th>
                    <th>Example</th>
                </tr>
            </thead>

            <tbody>
                <tr>
                    <td><code>-m</code></td>
                    <td>Create a home directory</td>
                    <td><code>useradd -m john</code></td>
                </tr>

                <tr>
                    <td><code>-M</code></td>
                    <td>Do not create a home directory</td>
                    <td><code>useradd -M john</code></td>
                </tr>

                <tr>
                    <td><code>-u</code></td>
                    <td>Specify a User ID (UID)</td>
                    <td><code>useradd -u 2000 john</code></td>
                </tr>

                <tr>
                    <td><code>-g</code></td>
                    <td>Specify a primary group</td>
                    <td><code>useradd -g developers john</code></td>
                </tr>

                <tr>
                    <td><code>-G</code></td>
                    <td>Specify supplementary groups</td>
                    <td><code>useradd -G wheel john</code></td>
                </tr>

                <tr>
                    <td><code>-s</code></td>
                    <td>Specify a login shell</td>
                    <td><code>useradd -s /bin/bash john</code></td>
                </tr>

                <tr>
                    <td><code>-d</code></td>
                    <td>Specify a home directory</td>
                    <td><code>useradd -m -d /data/john john</code></td>
                </tr>

                <tr>
                    <td><code>-c</code></td>
                    <td>Add a user description or comment</td>
                    <td><code>useradd -c "John Smith" john</code></td>
                </tr>

                <tr>
                    <td><code>-e</code></td>
                    <td>Set an account expiration date</td>
                    <td><code>useradd -e 2027-12-31 john</code></td>
                </tr>

                <tr>
                    <td><code>-r</code></td>
                    <td>Create a system account</td>
                    <td><code>useradd -r appuser</code></td>
                </tr>

                <tr>
                    <td><code>-D</code></td>
                    <td>Display default user creation settings</td>
                    <td><code>useradd -D</code></td>
                </tr>
            </tbody>
        </table>
    </div>

    <h2>4. Create a User with a Password</h2>

    <p>Create the user account:</p>

    <pre><code>useradd john</code></pre>

    <p>Assign a password to the user:</p>

    <pre><code>passwd john</code></pre>

    <p>Example output:</p>

    <pre><code>Changing password for user john.
New password:
Retype new password:
passwd: all authentication tokens updated successfully.</code></pre>

    <div class="warning">
        <strong>Important:</strong> By default, useradd does not
        assign a usable password to the newly created user.
        Use the passwd command to configure password authentication.
    </div>

    <h2>5. Verify the User Account</h2>

    <p>Use the id command to verify the newly created user.</p>

    <pre><code>id john</code></pre>

    <h3>Example Output</h3>

    <pre><code>uid=1001(john) gid=1001(john) groups=1001(john)</code></pre>

    <p>
        You can also verify the account by examining the
        <code>/etc/passwd</code> file.
    </p>

    <pre><code>grep '^john:' /etc/passwd</code></pre>

    <h3>Example Output</h3>

    <pre><code>john:x:1001:1001::/home/john:/bin/bash</code></pre>

    <h3>Understanding the /etc/passwd Fields</h3>

    <div class="table-wrapper">
        <table>
            <thead>
                <tr>
                    <th>Field</th>
                    <th>Example</th>
                    <th>Description</th>
                </tr>
            </thead>

            <tbody>
                <tr>
                    <td>1</td>
                    <td>john</td>
                    <td>Username</td>
                </tr>

                <tr>
                    <td>2</td>
                    <td>x</td>
                    <td>Password placeholder</td>
                </tr>

                <tr>
                    <td>3</td>
                    <td>1001</td>
                    <td>User ID (UID)</td>
                </tr>

                <tr>
                    <td>4</td>
                    <td>1001</td>
                    <td>Primary Group ID (GID)</td>
                </tr>

                <tr>
                    <td>5</td>
                    <td>Empty</td>
                    <td>User description or GECOS field</td>
                </tr>

                <tr>
                    <td>6</td>
                    <td>/home/john</td>
                    <td>Home directory</td>
                </tr>

                <tr>
                    <td>7</td>
                    <td>/bin/bash</td>
                    <td>Login shell</td>
                </tr>
            </tbody>
        </table>
    </div>

    <h2>6. Important User Management Files</h2>

    <div class="table-wrapper">
        <table>
            <thead>
                <tr>
                    <th>File or Directory</th>
                    <th>Purpose</th>
                </tr>
            </thead>

            <tbody>
                <tr>
                    <td><code>/etc/passwd</code></td>
                    <td>Stores user account information</td>
                </tr>

                <tr>
                    <td><code>/etc/shadow</code></td>
                    <td>Stores password hashes and password aging information</td>
                </tr>

                <tr>
                    <td><code>/etc/group</code></td>
                    <td>Stores group information</td>
                </tr>

                <tr>
                    <td><code>/etc/gshadow</code></td>
                    <td>Stores secure group information</td>
                </tr>

                <tr>
                    <td><code>/etc/default/useradd</code></td>
                    <td>Stores default user creation settings</td>
                </tr>

                <tr>
                    <td><code>/etc/login.defs</code></td>
                    <td>Defines user account configuration defaults</td>
                </tr>

                <tr>
                    <td><code>/etc/skel/</code></td>
                    <td>Contains template files for new home directories</td>
                </tr>
            </tbody>
        </table>
    </div>

    <h2>7. Related User Management Commands</h2>

    <div class="table-wrapper">
        <table>
            <thead>
                <tr>
                    <th>Command</th>
                    <th>Purpose</th>
                </tr>
            </thead>

            <tbody>
                <tr>
                    <td><code>useradd</code></td>
                    <td>Create a user account</td>
                </tr>

                <tr>
                    <td><code>usermod</code></td>
                    <td>Modify an existing user account</td>
                </tr>

                <tr>
                    <td><code>userdel</code></td>
                    <td>Delete a user account</td>
                </tr>

                <tr>
                    <td><code>passwd</code></td>
                    <td>Set or change a password</td>
                </tr>

                <tr>
                    <td><code>groupadd</code></td>
                    <td>Create a group</td>
                </tr>

                <tr>
                    <td><code>groupmod</code></td>
                    <td>Modify an existing group</td>
                </tr>

                <tr>
                    <td><code>groupdel</code></td>
                    <td>Delete a group</td>
                </tr>

                <tr>
                    <td><code>id</code></td>
                    <td>Display user and group IDs</td>
                </tr>

                <tr>
                    <td><code>chage</code></td>
                    <td>Manage password aging and expiration</td>
                </tr>
            </tbody>
        </table>
    </div>

    <h2>8. Practical Hands-On Lab</h2>

    <h3>Lab Objective</h3>

    <p>Create a user account with the following requirements:</p>

    <ul>
        <li>Username: student01</li>
        <li>Full name: Linux Student</li>
        <li>UID: 2500</li>
        <li>Primary group: developers</li>
        <li>Supplementary group: wheel</li>
        <li>Home directory: /home/student01</li>
        <li>Login shell: /bin/bash</li>
        <li>Account expiration: December 31, 2027</li>
    </ul>

    <h3>Step 1: Create the Primary Group</h3>

    <pre><code>groupadd developers</code></pre>

    <h3>Step 2: Create the User Account</h3>

    <pre><code>useradd -m -u 2500 \
-g developers \
-G wheel \
-c "Linux Student" \
-d /home/student01 \
-s /bin/bash \
-e 2027-12-31 \
student01</code></pre>

    <h3>Step 3: Assign a Password</h3>

    <pre><code>passwd student01</code></pre>

    <h3>Step 4: Verify the Account</h3>

    <pre><code>id student01
getent passwd student01
chage -l student01
ls -ld /home/student01</code></pre>

    <div class="warning">
        Perform this exercise on a dedicated training system.
        Ensure that UID 2500 is available and that the wheel
        group exists. Membership in wheel may grant
        administrative privileges through sudo.
    </div>

    <h2>9. Getting Additional Help</h2>

    <p>Display the useradd manual page:</p>

    <pre><code>man useradd</code></pre>

    <p>Display available command options:</p>

    <pre><code>useradd --help</code></pre>

    <p>Display default user creation settings:</p>

    <pre><code>useradd -D</code></pre>

    <div class="exam-tip">
        <h3>RHCSA Exam Tip</h3>

        <p>
            Practice creating users with specific UIDs,
            primary groups, supplementary groups, login shells,
            custom home directories, and account expiration dates.
        </p>

        <p>
            User and group management is a fundamental skill
            for the Red Hat Certified System Administrator
            (RHCSA) certification.
        </p>

        <strong>
            Always verify your configuration after completing
            a system administration task.
        </strong>
    </div>

    <div class="footer">
        <strong>TRINITECH CONSULTING</strong>
        <br>
        Linux System Administration Training
        <br>
        Hands-On Skills | RHCSA Preparation
        <br>
        &copy; 2026 Trinitech Consulting
    </div>

</div>

</body>
</html>

    <p>Application Status: Running</p>
    <p>Version: 1.0</p>
    """


@app.route("/health")
def health():
    return jsonify(
        application="trinitech-devops-app",
        status="healthy",
        version="1.0"
    ), 200


if __name__ == "__main__":
    app.run(
        host="0.0.0.0",
        port=8080
    )
