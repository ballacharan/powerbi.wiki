Delivery Date = 
VAR OrderedDate = MAX('YourTableName'[Ordered Date])
VAR WorkingDaysToAdd = 5

-- Create a table of working days between the ordered date and the delivery date
VAR WorkingDaysTable =
    GENERATESERIES(OrderedDate + 1, OrderedDate + 10, 1)

-- Filter out weekends and holidays
VAR FilteredWorkingDays =
    FILTER(
        WorkingDaysTable,
        WEEKDAY([Value], 2) < 6 && -- Exclude Saturdays and Sundays
        NOT(ISINSCOPE('Holidays'[Date])) -- Exclude holidays
    )

-- Select the 5th working day
VAR DeliveryDate =
    SELECTCOLUMNS(
        TOPN(WorkingDaysToAdd, FilteredWorkingDays, [Value], ASC),
        "Date", [Value]
    )

RETURN
    MAXX(DeliveryDate, [Date])
