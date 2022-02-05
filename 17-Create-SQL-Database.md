# Create a SQL Database

There are a number of options that we can store data from streamed from the Altair emulator. We are going to use Azure SQL as it can be used as a [direct query data source](https://docs.microsoft.com/power-bi/connect-data/desktop-use-directquery) by Power BI.

## Create a SQL Server database

1. Select **create a resource**.
1. Search **Azure SQL**.
1. Select **Azure SQL**.
1. Select **Create**.
1. From the SQL databases section, select **Single database**.
1. Select **Create**.
1. Select the same resource group you created for the Event hub.
1. Select **Create new** Server.
1. Name the Server, it must be globally unique.
1. Select the same location as the Event hub you created.
1. Set the **Server admin login** name
1. Set the database password.
1. Select **OK** to create the SQL Server.

### Configure the database tier

1. Select **Configure database**.
1. Select **Basic** service tier.
1. Select **Apply**

### Create the service

1. Select **Review + create**.
1. Select **Create**.
1. Select **Go to resource**.
