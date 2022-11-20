To create a format, put the file in /jobs folder

This is the file format.

<pre>

job:
  name: "Job name"
  type: PLAYER_BREAK_BLOCK

  items:

    ITEM_NAME:
      money: 2
      xp: 2

    ITEM_NAME2:
      money: 5
      xp: 5

</pre>

* To see all job-type [click here.](https://github.com/devblook/workity/wiki/Event-types).

To create a item, put here.
<pre>
ITEM_NAME:
  money: 5
  xp: 5
</pre>

money: The money that you gain [Vault needed].
xp: The xp from the job that you gain to increment level.