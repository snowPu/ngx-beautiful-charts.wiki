![Gantt Chart in Angular](https://github.com/snowPu/ngx-beautiful-charts/blob/master/chart-images/timeline-chart.png)

#### TypeScript:
```
timelineChartData = [
    { time: 1,
      displayTime: 'January',
      text: 'This is what happened in January'
    }, { time: 2,
      displayTime: 'February',
      text: 'This is what happened in February'
    }, { time: 3,
      displayTime: 'March',
      text: 'This is what happened in March'
    }, { time: 4,
      displayTime: 'April',
      text: 'This is what happened in April'
    }, { time: 5,
      displayTime: 'May',
      text: 'This is what happened in May'
    }, { time: 6,
      displayTime: 'June',
      text: 'This is what happened in 2014'
    }, { time: 7,
      displayTime: 'July',
      text: 'This is what happened in 2016'
    }, { time: 8,
      displayTime: 'August',
      text: 'This is what happened in 2018'
    }, { time: 9,
      displayTime: 'September',
      text: 'This is what happened in 2018'
    }, { time: 10,
      displayTime: 'October',
      text: 'This is what happened in 2018'
    }, { time: 11,
      displayTime: 'November',
      text: 'This is what happened in 2018'
    }, { time: 12,
      displayTime: 'December',
      text: 'This is what happened in 2020'
    }
  ];
```

#### HTML:
```
<ngx-timeline-chart [width]="1100" [height]="500"
[data]="timelineChartData" colorScheme="cool"></ngx-timeline-chart>
```