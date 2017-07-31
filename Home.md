 CellConfigureBefore leftCofigureCell = ^(LeftCell *cell, NSArray *lefArr, NSIndexPath *indexPath) {
        [cell configureForPhoto:lefArr];
    };
    
    CellConfigureBefore rightCofigureCell = ^(RightCell *cell, NSArray *rightArr, NSIndexPath *indexPath) {
        [cell configureForPhoto:rightArr];
    };

    LFlinkageTableView *tableV = [[LFlinkageTableView alloc] initWithFrame:self.view.bounds delegate:self  leftTableViewWidth:100 configureLeftCell:leftCofigureCell configureRightCell:rightCofigureCell];
    tableV.leftCellClassName = @"LeftCell";
    tableV.rightCellClassName = @"RightCell";
    [tableV addLeftModels:leftArr rightModels:rightArr];
    [self.view addSubview:tableV];
