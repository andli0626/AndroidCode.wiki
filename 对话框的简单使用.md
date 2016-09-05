    new AlertDialog.Builder(con)
    .setIcon(R.drawable.epoint2)
    .setTitle(con.getString(R.string.prjname))
    .setMessage(message)
    .setPositiveButton("是", listener)
    .setNegativeButton("否", null)
    .create()
    .show();