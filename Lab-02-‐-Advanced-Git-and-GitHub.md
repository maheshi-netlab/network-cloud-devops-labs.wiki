<html>
<body>
<!--StartFragment--><h1><span>Lab 02 - Advanced Git and GitHub</span></h1><h2><span>Objectives</span></h2><ul><li><p><span>Git branching and feature workflows</span></p></li><li><p><span>Git clone and fork</span></p></li><li><p><span>Git commits and pushes</span></p></li><li><p><span>GitHub Pull Requests</span></p></li><li><p><span>Code reviews</span></p></li><li><p><span>Merge conflict resolution</span></p></li></ul><h2><span>Branching Strategy</span></h2>

| Branch | Purpose |
|---|---|
| main | Stable development branch |
| feature/lab02-git-workflow | Lab 02 feature development |
| engineer-a/firewall-policy | Engineer A firewall changes |
| engineer-b/firewall-logging | Engineer B firewall logging changes |

<h2><span>Pull Request Workflow</span></h2><ol start="1"><li><p><span>Create a feature branch.</span></p></li><li><p><span>Make configuration changes.</span></p></li><li><p><span>Stage and commit changes.</span></p></li><li><p><span>Push the branch to GitHub.</span></p></li><li><p><span>Create a Pull Request.</span></p></li><li><p><span>Review changes and comments.</span></p></li><li><p><span>Merge into main.</span></p></li></ol><h2><span>Merge Conflict Scenario</span></h2><p><span>Two engineers independently modified:</span></p><p><code><span>labs/02-advanced-git/network-security.conf</span></code></p><p><span>Engineer A selected a STRICT firewall policy.</span></p><p><span>Engineer B selected a PERMISSIVE firewall policy and DEBUG logging.</span></p><p><span>Git detected conflicting changes during the merge.</span></p><h2><span>Conflict Resolution</span></h2><p><span>Final configuration:</span></p><ul><li><p><span>FIREWALL_POLICY=STRICT</span></p></li><li><p><span>ALLOW_HTTPS=true</span></p></li><li><p><span>ALLOW_HTTP=false</span></p></li><li><p><span>LOG_LEVEL=DEBUG</span></p></li></ul><h2><span>Important Git Commands</span></h2><pre><code><span>git branch
git switch -c branch-name
git diff
git merge branch-name
git status
git add filename
git commit -m "message"
git push</span></code></pre><h2><span>Lessons Learned</span></h2><ul><li><p><span>Work independently using feature branches.</span></p></li><li><p><span>Review configuration changes before merging.</span></p></li><li><p><span>Resolve conflicts manually.</span></p></li><li><p><span>Preserve security requirements during conflict resolution.</span></p></li><li><p><span>Document engineering decisions.</span></p></li></ul><!--EndFragment-->
</body>
</html>