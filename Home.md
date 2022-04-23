This executable script file is intended to be called by Touchegg to allow switching between opening applications using swipe guesture. For example, to switch to another opening application using 4-finger swipe down, do as followings:
1. Install touchegg and make sure it's up and running (more details can be found here [https://github.com/JoseExposito/touchegg](https://github.com/JoseExposito/touchegg))
2. Download and copy the `switchapp` script to `/usr/bin`
3. Open this file `~/.config/touchegg/touchegg.conf` and add the following lines inside `<application>` tag:
<pre>
&lt;gesture type=&quot;SWIPE&quot; fingers=&quot;4&quot; direction=&quot;DOWN&quot;&gt;
    &lt;action type=&quot;RUN_COMMAND&quot;&gt;
	&lt;repeat&gt;false&lt;/repeat&gt;
	&lt;command&gt;switchapp&lt;/command&gt;
	&lt;on&gt;begin&lt;/on&gt;
    &lt;/action&gt;
&lt;/gesture&gt;
</pre>
4. reboot or press Alt+F2 then type 'r' without quotes