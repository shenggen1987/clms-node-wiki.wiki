# progress
进度条

===html 代码
```
 <div class="col-lg-12">
    <div class="ibox float-e-margins">
        <div class="ibox-title">
            <h5>Progress Bars</h5>
            <div class="ibox-tools">
                <a class="collapse-link">
                    <i class="fa fa-chevron-up"></i>
                </a>
                <a class="dropdown-toggle" data-toggle="dropdown" href="#">
                    <i class="fa fa-wrench"></i>
                </a>
                <ul class="dropdown-menu dropdown-user">
                    <li><a href="#">Config option 1</a>
                    </li>
                    <li><a href="#">Config option 2</a>
                    </li>
                </ul>
                <a class="close-link">
                    <i class="fa fa-times"></i>
                </a>
            </div>
        </div>
        <div class="ibox-content" style="display: block;">
            <h5>Basic ProgressBars</h5>
            <div class="progress">
                <div style="width: 35%" aria-valuemax="100" aria-valuemin="0" aria-valuenow="35" role="progressbar" class="progress-bar progress-bar-success">
                    <span class="sr-only">35% Complete (success)</span>
                </div>
            </div>
            <div class="progress">
                <div style="width: 35%; display: block;float:right" aria-valuemax="100" aria-valuemin="0" aria-valuenow="35" role="progressbar" class="progress-bar progress-bar-success">
                    <span class="sr-only">35% Complete (success)</span>
                </div>
            </div>
            <div class="progress progress-bar-default">
                <div style="width: 43%" aria-valuemax="100" aria-valuemin="0" aria-valuenow="43" role="progressbar" class="progress-bar">
                    <span class="sr-only">43% Complete (success)</span>
                </div>
            </div>
            <h5>Striped Progressbars</h5>
            <div class="progress progress-striped">
                <div style="width: 50%" aria-valuemax="100" aria-valuemin="0" aria-valuenow="50" role="progressbar" class="progress-bar progress-bar-warning">
                    <span class="sr-only">40% Complete (success)</span>
                </div>
            </div>
            <h5>Active Progressbars</h5>
            <div class="progress progress-striped active">
                <div style="width: 75%" aria-valuemax="100" aria-valuemin="0" aria-valuenow="75" role="progressbar" class="progress-bar progress-bar-danger">
                    <span class="sr-only">40% Complete (success)</span>
                </div>
            </div>
            <h5>Stacked Progressbars</h5>
            <div class="progress progress-striped active">
                <div style="width: 30%" class="progress-bar progress-bar-success">
                    <span class="sr-only">30% Complete (success)</span>
                </div>
                <div style="width: 20%" class="progress-bar progress-bar-warning">
                    <span class="sr-only">15% Complete (warning)</span>
                </div>
                <div style="width: 40%" class="progress-bar progress-bar-danger">
                    <span class="sr-only">40% Complete (danger)</span>
                </div>
            </div>
        </div>
    </div>
</div>
```
