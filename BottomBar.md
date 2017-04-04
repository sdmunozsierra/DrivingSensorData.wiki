# BottomBar

I tought this deserved a complete page because of the issues that I had to implement it, hopefully this can benefit someone new to the component as me.

## Installation
The official [BottomBar](https://github.com/roughike/BottomBar) repository is under maintenance at github by roughike. The link lists all the features and information to get started.

__Easiest__ way to install:
1. Go to your Apps's Graddle Scripts 
2. Go into build.gradle (Module:App)
3. Under dependencies add: `compile 'com.roughike:bottom-bar:2.2.0'`
4. Build Graddle 

## Implementation Design

If you are going to use _fragments_ and different activities for your App, the correct way is to use  OnTabSelected implementation.

Due to my project being at the end of the development stage I could't manage to change everything into fragments so I got stucked with only the main activity. To overcome the problem I used the bar as a 'ButtonBar' *pun intended* instead. It works by creating OnClickListeners for every tab and use them by click than by continuous selection.
To make that work add the following to your activity:
1. Implement View.OnClickListener
2. Find your BottomBar Tabs by Id and add a click listener as follows:
```java
    findViewById(R.id.tab_readRecords).setOnClickListener(this);
    findViewById(R.id.tab_startRecording).setOnClickListener(this);
    findViewById(R.id.tab_deleteFile).setOnClickListener(this);
```
3. Override OnClick methods and place your "button's" content inside the switch case.
```java
    @Override
    public void onClick(View v) {
        Class clazz = null;
        switch (v.getId()) {
            case R.id.tab_readRecords:
                //You can call other activities
                startActivity(new Intent(MainActivity.this, readFile.class));
                break;
            case R.id.tab_startRecording:
                //Call other classes
                clazz = FiveColorChangingTabsActivity.class;
                break;
            case R.id.tab_deleteFile:
                //Whole opertions
                File fileName = new File(FileHelper.path + FileHelper.fileName);
                if (FileHelper.deleteFile(fileName)) {
                    Toast.makeText(MainActivity.this, "Deleted file", Toast.LENGTH_SHORT).show();
                } else {
                    Toast.makeText(MainActivity.this, "Error delete file!!!", Toast.LENGTH_SHORT).show();
                }
                break;
        }
    }
```
4. Enjoy your new 'ButtonBar'