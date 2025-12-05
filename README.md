

## ALU PeerPal

Peerpal API - A comprehensive platform for connecting students with study buddies, managing study sessions, and providing help through a ticket system.

### Key Features

- **Study Buddy Matching**: Connect learners with experienced students based on skills and availability
- **Session Management**: Book, confirm, and manage study sessions with integrated Google Calendar and Meet
- **Real Google Calendar Integration**: Automatic calendar event creation with Google Meet links
- **Ticket System**: Create and manage help requests with file attachments and comments
- **User Management**: Comprehensive user profiles with skills, availability, and verification
- **Notification System**: In-app notifications for all platform activities

### Google Calendar Integration

This application features **real Google Calendar API integration** with:
- Automatic calendar event creation for study sessions
- Google Meet link generation for each session
- Participant email management and invitations
- Event updates when session details change
- Event deletion when sessions are cancelled
- Support for both Service Account and OAuth2 authentication

For setup instructions, see [GOOGLE_CALENDAR_SETUP.md](./GOOGLE_CALENDAR_SETUP.md)

## API Documentation

### Authentication
All endpoints require JWT authentication except for registration and login.
```
Authorization: Bearer <jwt-token>
```

### Core Modules

#### 1. Study Buddy Module (`/study-buddies`)
- **GET /study-buddies** - Search for available study buddies with skills and availability filters
- **GET /study-buddies/my-profile** - Get current user's buddy profile
- **POST /study-buddies** - Register as a study buddy
- **PATCH /study-buddies/:id** - Update study buddy profile

#### 2. Session Management (`/sessions`)
- **POST /sessions** - Book a new study session (automatically creates Google Calendar event)
- **GET /sessions** - Get all sessions with advanced filtering
- **GET /sessions/my-sessions** - Get current user's sessions
- **GET /sessions/:id** - Get session details
- **PATCH /sessions/:id** - Update session (confirm, cancel, add feedback)
- **DELETE /sessions/:id** - Cancel session (deletes calendar event)
- **POST /sessions/sync-calendar** - Sync calendar events for existing sessions

#### 3. Ticket System (`/tickets`)
- **POST /tickets** - Create a help ticket with attachments
- **GET /tickets** - Get all tickets with filtering
- **GET /tickets/my-tickets** - Get current user's tickets
- **GET /tickets/:id** - Get ticket details
- **PATCH /tickets/:id** - Update ticket or claim ticket
- **POST /tickets/:id/comments** - Add comment to ticket

#### 4. User Management (`/users`)
- **GET /users/profile** - Get current user profile
- **PATCH /users/profile** - Update user profile
- **POST /users/skills** - Add skills to user profile
- **DELETE /users/skills/:skill** - Remove skill from profile
- **GET /users/verification-document** - Get verification document
- **POST /users/verification-document** - Upload verification document

#### 5. Statistics (`/stats`)
- **GET /stats/overview** - Platform overview statistics
- **GET /stats/sessions** - Session-related statistics
- **GET /stats/tickets** - Ticket-related statistics
- **GET /stats/users** - User-related statistics
- **GET /stats/upcoming-sessions** - Upcoming sessions for current user
- **GET /stats/recent-tickets** - Recent tickets for current user

#### 6. Notifications (`/notifications`)
- **GET /notifications** - Get user notifications with pagination
- **PATCH /notifications/:id/read** - Mark notification as read
- **PATCH /notifications/mark-all-read** - Mark all notifications as read
- **DELETE /notifications/:id** - Delete notification

#### 7. Google Calendar Integration (`/google-calendar`)
- **GET /google-calendar/health** - Check Google Calendar API connection
- **GET /google-calendar/upcoming** - Get upcoming calendar events

### Google Calendar Features

When sessions are created, the system automatically:
1. Creates a Google Calendar event with session details
2. Generates a Google Meet link for the session
3. Adds both participants (buddy and learner) to the event
4. Sends calendar invitations to both participants
5. Sets up reminders (24 hours and 15 minutes before)

When sessions are updated:
- Calendar events are automatically updated with new details
- Participants receive updated invitations

When sessions are cancelled:
- Calendar events are automatically deleted
- Participants receive cancellation notifications

### Environment Configuration

The application requires these environment variables:

```env
# Database
DATABASE_URL="postgresql://username:password@localhost:5432/study_buddy_db"

# JWT
JWT_SECRET="your-jwt-secret"

# Google Calendar API
GOOGLE_CALENDAR_TYPE="service_account"
GOOGLE_CALENDAR_PROJECT_ID="your-project-id"
GOOGLE_CALENDAR_CLIENT_EMAIL="service-account@project.iam.gserviceaccount.com"
GOOGLE_CALENDAR_PRIVATE_KEY="-----BEGIN PRIVATE KEY-----\n...\n-----END PRIVATE KEY-----\n"
# ... other Google Calendar credentials

# AWS S3 (for file uploads)
AWS_ACCESS_KEY_ID="your-access-key"
AWS_SECRET_ACCESS_KEY="your-secret-key"
AWS_REGION="us-west-2"
AWS_S3_BUCKET_NAME="your-bucket"

# Email (Resend)
RESEND_API_KEY="your-resend-api-key"
```

See `.env.example` for the complete configuration template.

## Database Migration

After setting up the environment variables, run the database migration:

```bash
npx prisma migrate dev --name init
```

This will create all necessary tables including the new calendar event tracking fields.

## Project setup

```bash
$ yarn install
```

## Compile and run the project

```bash
# development
$ yarn run start

# watch mode
$ yarn run start:dev

# production mode
$ yarn run start:prod
```

## Run tests

```bash
# unit tests
$ yarn run test

# e2e tests
$ yarn run test:e2e

# test coverage
$ yarn run test:cov
```

## Deployment

# Deploying a NestJS App with Prisma and PostgreSQL to AWS Elastic Beanstalk

In this guide, we will walk through deploying a NestJS application (using Prisma ORM and a PostgreSQL database) to AWS Elastic Beanstalk. We will cover both **manual setup via the AWS Console** and an **Infrastructure-as-Code approach with Terraform**. Key steps include creating the Elastic Beanstalk environment, provisioning an RDS PostgreSQL database, configuring IAM roles and users, setting up CI/CD with GitHub Actions, and handling Prisma-specific deployment considerations. The guide prioritizes clarity, accuracy, security best practices, and automation.

## Prerequisites

- **NestJS Application** with Prisma already set up (including a `schema.prisma` and migrations or seed script if applicable).
- **AWS Account** with appropriate permissions to create the resources.
- For Terraform: **Terraform CLI** installed, and AWS credentials configured for it.
- For CI/CD: A **GitHub repository** for your NestJS app.

## Step 1: Create an Elastic Beanstalk Application and Environment

Elastic Beanstalk (EB) will host our NestJS API. We need to create an **EB Application** (a logical group for environments) and an **Environment** (the actual running instance configuration).

- **Manual (AWS Console):** Go to the Elastic Beanstalk service in the AWS Console and click “Create Application.” 
  1. Select "Web server environment" (since this is an API server) ([Deploy your NestJS API on AWS Elastic Beanstalk | by Juan P. Lima | Medium](https://medium.com/@juanpireslima/deploy-your-nestjs-api-on-aws-elastic-beanstalk-884e06e3ac5f#:~:text=In%20the%20first%20creation%20step%2C,our%20API%20will%20be%20running)). Give your application a name and environment name (these cannot be easily changed later) ([Deploy your NestJS API on AWS Elastic Beanstalk | by Juan P. Lima | Medium](https://medium.com/@juanpireslima/deploy-your-nestjs-api-on-aws-elastic-beanstalk-884e06e3ac5f#:~:text=In%20the%20first%20creation%20step%2C,our%20API%20will%20be%20running)).
  2. Choose the **Platform** as *Node.js*. Select a platform version (e.g. Node.js 18 running on 64-bit Amazon Linux 2). For this tutorial, Node.js 18 is used as an example ([Deploy your NestJS API on AWS Elastic Beanstalk | by Juan P. Lima | Medium](https://medium.com/@juanpireslima/deploy-your-nestjs-api-on-aws-elastic-beanstalk-884e06e3ac5f#:~:text=First%20Step)).
  3. For application code, you can start with a sample application (you will upload your code later) ([Deploy your NestJS API on AWS Elastic Beanstalk | by Juan P. Lima | Medium](https://medium.com/@juanpireslima/deploy-your-nestjs-api-on-aws-elastic-beanstalk-884e06e3ac5f#:~:text=Next%2C%20we%20must%20choose%20the,to%20help%20us%20choose%20the)). For environment type, choose **Single instance** for simplicity (or **Load balanced** for production high-availability) ([Deploy your NestJS API on AWS Elastic Beanstalk | by Juan P. Lima | Medium](https://medium.com/@juanpireslima/deploy-your-nestjs-api-on-aws-elastic-beanstalk-884e06e3ac5f#:~:text=be%20created%20by%20Elastic%20Beanstalk%2C,Elastic%20Beanstalk%20will%20be%20creating)) ([Deploy your NestJS API on AWS Elastic Beanstalk | by Juan P. Lima | Medium](https://medium.com/@juanpireslima/deploy-your-nestjs-api-on-aws-elastic-beanstalk-884e06e3ac5f#:~:text=volume%2C%20and%20also%20set%20up,Elastic%20Beanstalk%20will%20be%20creating)).
  4. In **Configuration**, you'll be prompted to select or create roles (we will create those in a later step) and an EC2 Key Pair for SSH (you can create one in the EC2 console under Key Pairs) ([Deploy your NestJS API on AWS Elastic Beanstalk | by Juan P. Lima | Medium](https://medium.com/@juanpireslima/deploy-your-nestjs-api-on-aws-elastic-beanstalk-884e06e3ac5f#:~:text=Going%20to%20the%20next%20step%2C,can%20create%20this%20on%20IAM)). Select the EC2 Instance Profile (IAM role) for your instances – if one doesn’t exist yet, you can create it on the fly (see Step 3).
  5. (Optional) In **Networking**, choose a VPC and subnets. If you plan to use an RDS database that is not publicly accessible, ensure your EB instances are in the same VPC and have access to the DB subnets. You can also choose whether the instances get a public IP. For this guide, you might allow a public IP for the EB instance (especially if using a single-instance environment) ([Deploy your NestJS API on AWS Elastic Beanstalk | by Juan P. Lima | Medium](https://medium.com/@juanpireslima/deploy-your-nestjs-api-on-aws-elastic-beanstalk-884e06e3ac5f#:~:text=On%20the%20next,public%20and%20choosing%20two%20subnets)).
  6. Review and create the environment. It will take a few minutes to launch. Once ready, EB will provide a **URL** for your environment (e.g. `myapp-env.eba-xyz.us-east-1.elasticbeanstalk.com`) ([Deploy your NestJS API on AWS Elastic Beanstalk | by Juan P. Lima | Medium](https://medium.com/@juanpireslima/deploy-your-nestjs-api-on-aws-elastic-beanstalk-884e06e3ac5f#:~:text=Accessing%20your%20sample%20Elastic%20Beanstalk,Application)). Initially, it will show a sample Node.js page confirming the environment is up ([Deploy your NestJS API on AWS Elastic Beanstalk | by Juan P. Lima | Medium](https://medium.com/@juanpireslima/deploy-your-nestjs-api-on-aws-elastic-beanstalk-884e06e3ac5f#:~:text=By%20accessing%20it%2C%20you%20are,going%20to%20see%20this%20page)) ([Deploy your NestJS API on AWS Elastic Beanstalk | by Juan P. Lima | Medium](https://medium.com/@juanpireslima/deploy-your-nestjs-api-on-aws-elastic-beanstalk-884e06e3ac5f#:~:text=Sample%20Page)).


**Note:** Elastic Beanstalk expects the application to listen on port **8080** by default. Ensure your NestJS app is configured to use the port from the environment (typically `process.env.PORT`) or explicitly listen on 8080, otherwise health checks will fail ([Deploy your NestJS API on AWS Elastic Beanstalk | by Juan P. Lima | Medium](https://medium.com/@juanpireslima/deploy-your-nestjs-api-on-aws-elastic-beanstalk-884e06e3ac5f#:~:text=Now%20it%E2%80%99s%20time%20to%20deploy,project%20on%20the%20right%20port)). For example, in NestJS you might use:
```typescript
const port = process.env.PORT || 3000;
await app.listen(port);
```
This will handle the EB scenario where `PORT=8080` is set automatically.

## Step 2: Set Up a PostgreSQL Database via Amazon RDS

Your NestJS app needs a PostgreSQL database. We will create an RDS PostgreSQL instance and connect our EB app to it.

- **Manual (AWS Console):** Go to the RDS service and create a new **PostgreSQL** database (Standard Create).
  1. Choose the engine **PostgreSQL** and a suitable version.
  2. For **Credentials**, set a master username and password (save these securely; we'll use them in the app config).
  3. For **Instance size**, choose an instance class (e.g. `db.t3.micro` for testing).
  4. For **Connectivity**, select the same VPC as your Elastic Beanstalk environment. Decide whether to make the DB publicly accessible. **Best practice:** *keep the database **private*** (not publicly accessible) and ensure the EB instance can access it via VPC networking. If private, place the DB in private subnets and the EB instance either in the same private subnets or in public subnets with a routing to the DB subnets.
  5. Configure **Security Groups** such that the EB EC2 instances can talk to the RDS on its port (5432). For example, you might create a security group for the database that allows inbound PostgreSQL (5432) from the security group of the EB instances (or from the VPC CIDR). If using default VPC and default security group for both, this is often handled (default SG allows all inbound from itself).
  6. Finish creating the database and wait for it to be available. Note down the **Endpoint** (host address) and the **Port** (usually 5432).

  Once the DB is ready, you’ll have the details needed to connect: hostname, port, database name, username, and password. Elastic Beanstalk can pass these to your application via environment variables. A common practice with Prisma is to use a single `DATABASE_URL` environment variable. (If you had used EB’s built-in **“Add database”** feature during environment creation, EB would automatically provide `RDS_HOSTNAME`, `RDS_PORT`, `RDS_DB_NAME`, etc. ([Adding a database to your Elastic Beanstalk environment - AWS Elastic Beanstalk](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/using-features.managing.db.html#:~:text=It%20takes%20about%2010%20minutes,through%20the%20following%20environment%20properties)) ([Adding a database to your Elastic Beanstalk environment - AWS Elastic Beanstalk](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/using-features.managing.db.html#:~:text=)), but here we are setting up the database separately for more control.)

## Step 3: Create an EC2 Instance Profile and IAM Roles for Elastic Beanstalk

Elastic Beanstalk runs your application on EC2 instances. These instances need an **IAM Instance Profile** attached that gives them permissions to do things like download your application from S3 and write logs to CloudWatch or S3. By default, AWS often expects an instance profile named **`aws-elasticbeanstalk-ec2-role`** to exist.

- **Manual (AWS Console):** Go to the IAM service:
  1. Navigate to **Roles** and click "Create Role". Choose **AWS Service** -> **EC2** as the trusted entity (since this role will be assumed by EC2 instances).
  2. Attach policies that allow necessary EB actions. AWS provides managed policies for Elastic Beanstalk EC2 instances: for example, attach **`AWSElasticBeanstalkWebTier`** and **`AWSElasticBeanstalkMulticontainerDocker`** (for Node.js, the WebTier policy is usually sufficient). These policies grant permissions for things like S3 (to fetch application versions) and logging ([Elastic Beanstalk Service roles, instance profiles, and user policies - AWS Elastic Beanstalk](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/concepts-roles.html#:~:text=,AWS%20services%20on%20your%20behalf)) ([Elastic Beanstalk Service roles, instance profiles, and user policies - AWS Elastic Beanstalk](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/concepts-roles.html#:~:text=,and%20uploading%20logs%20to%20S3)).
  3. Name the role (e.g. `aws-elasticbeanstalk-ec2-role`) and create it. 
  4. **Create Instance Profile:** In IAM, switch to the **Instance Profiles** section (or the "Roles" detail page might show an **Instance profile** tab). If not automatically created with the same name, create a new instance profile and associate the role you just created. (An instance profile is a container for the role that EC2 can use).
  5. Back in the EB environment creation (Step 1), choose this role as the EC2 Instance Profile for your environment. Elastic Beanstalk will now apply this role to all EC2 instances it launches ([Elastic Beanstalk Service roles, instance profiles, and user policies - AWS Elastic Beanstalk](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/concepts-roles.html#:~:text=If%20your%20AWS%20account%20doesn%E2%80%99t,steps%20to%20create%20your%20environment)).

  *Why this is needed:* New AWS accounts no longer create the default `aws-elasticbeanstalk-ec2-role` automatically. If it’s missing, EB environment creation will error out. By creating it ourselves, we ensure EB instances can assume the role and have the needed permissions ([Elastic Beanstalk Service roles, instance profiles, and user policies - AWS Elastic Beanstalk](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/concepts-roles.html#:~:text=If%20your%20AWS%20account%20doesn%E2%80%99t,steps%20to%20create%20your%20environment)).


## Step 4: Link the GitHub Repository to the Deployment Process

Now that we have an IAM user for deployment, we need to connect our GitHub repository to AWS using those credentials so that GitHub Actions can deploy. This isn’t so much an AWS Console step as it is setting up secrets in GitHub and preparing our code for deployment.

- **Manual (GitHub setup):** In your GitHub repository, go to **Settings > Secrets and variables > Actions** (or **Settings > Secrets** in older versions). Create the following **Repository Secrets**:
  - `AWS_ACCESS_KEY_ID` – set this to the Access Key ID from the IAM user (from Step 4).
  - `AWS_SECRET_ACCESS_KEY` – the Secret Access Key from Step 4.
  - `AWS_REGION` – the AWS region you are deploying to (e.g. `us-east-1`).
  - (Optionally) `EB_APPLICATION` and `EB_ENVIRONMENT` – the names of your Elastic Beanstalk Application and Environment. This can help keep your GitHub Actions workflow generic. For example, `EB_APPLICATION = my-nestjs-app` and `EB_ENVIRONMENT = my-nestjs-env` (the ones you chose in Step 1).

  By storing these in GitHub Secrets, we ensure the sensitive values (keys, etc.) are not exposed in code. GitHub Actions will be able to reference them securely.

## Step 5: Configure Elastic Beanstalk Environment Variables (e.g. DATABASE_URL)

Your application likely needs certain environment variables in production – most importantly the database connection string. We set this in Terraform earlier, but if you are using the AWS Console for configuration:

- **Manual (AWS Console):** Open your Elastic Beanstalk environment in the console, go to **Configuration**, and edit the **Software** settings (or look for an “Environment properties” section). Add the necessary variables, for example:
  - `DATABASE_URL` – e.g. `postgresql://username:password@your-db-endpoint:5432/appdb` (the connection string to your RDS database).
  - Any other secrets or config (if any) your NestJS app needs (like API keys, etc.). Avoid hard-coding secrets in your code; use environment variables here instead.
  - Optionally, set `NODE_ENV = production` for Node best practices.
  - **Prisma-specific:** If you did not move the `prisma` CLI to dependencies, you may need to set `NPM_USE_PRODUCTION = false` here. This tells EB to install devDependencies as well (ensuring the Prisma CLI is present to run generate or migrations) ([Caveats when deploying to AWS platforms | Prisma Documentation](https://www.prisma.io/docs/orm/prisma-client/deployment/caveats-when-deploying-to-aws-platforms#:~:text=1.%20Add%20the%20,environment)). Another way is to include the Prisma CLI as a dependency instead of devDependency ([Caveats when deploying to AWS platforms | Prisma Documentation](https://www.prisma.io/docs/orm/prisma-client/deployment/caveats-when-deploying-to-aws-platforms#:~:text=This%20error%20happens%20because%20AWS,remedy%20this%20you%20can%20either)) (so it gets installed even with production install). We will address this in the next step.

  Apply the changes. EB will apply these env vars to the instances (triggering a configuration update). Your NestJS app can now read `process.env.DATABASE_URL` to connect to the database.

## Troubleshooting Common Issues

1. **Application not starting**: Check the logs in Elastic Beanstalk > Logs. Common issues:
   - Port configuration: Ensure your app listens on the port provided by Elastic Beanstalk (usually via `process.env.PORT`).
   - Environment variables: Make sure all required env vars are set in the EB console or via Terraform.
   - Database connection: Verify the `DATABASE_URL` is correct and the database is accessible from the EB instance.

2. **Prisma issues**: If you encounter errors related to Prisma:
   - Ensure the Prisma Client is generated: `npx prisma generate` (this should be part of your build or deploy script).
   - Check database migrations: Ensure the database schema is up-to-date with your Prisma schema.

3. **Google Calendar integration not working**: If the Google Calendar features are not functioning:
   - Verify the Google Calendar API credentials are correct and have the necessary permissions.
   - Check the application logs for any errors related to Google Calendar API calls.

4. **File uploads to S3 failing**: If your application uses AWS S3 for file uploads and it's failing:
   - Ensure the S3 bucket exists and the name is correct in your environment variables.
   - Check the IAM role permissions: The role attached to your EB instances should have permissions to access the S3 bucket.

5. **CORS issues**: If your frontend cannot access the API:
   - Ensure CORS is configured in your NestJS application to allow requests from your frontend's origin.

6. **Health check failures**: If Elastic Beanstalk reports the environment as unhealthy:
   - Check the health check URL (default is `/health`). Ensure your application responds to this path.
   - Review the application and server logs for any errors.

For any persistent issues, consult the AWS Elastic Beanstalk documentation or seek help from the community forums with specific error messages and logs.
