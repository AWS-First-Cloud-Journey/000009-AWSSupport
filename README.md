# AWS Support Workshop

A comprehensive workshop on AWS Support services, support plans, and managing support requests as part of the AWS First Cloud Journey series.

## 🎯 Overview

This workshop introduces participants to **AWS Support** services, covering different support plans, accessing support, and effectively managing support requests. Learn how to leverage AWS Support to ensure successful operation of your AWS solutions.

## 📋 Prerequisites

- Active AWS account
- Basic understanding of AWS services
- Access to AWS Management Console

## 🏗️ Workshop Structure

### 1. AWS Support Plans
Learn about the four AWS Support packages:
- **Basic Package**: Fundamental support for account and billing
- **Developer Package**: Building block architecture support
- **Business Package**: Use-case specific guidance and Trusted Advisor
- **Enterprise Package**: Technical Account Manager and prioritized support

### 2. Access AWS Support
- Understanding support request types
- Changing support packages
- Navigating the Support Center

### 3. Manage Support Requests
- Creating effective support requests
- Selecting appropriate severity levels
- Best practices for case management

## 🚀 Getting Started

### Local Development

This workshop uses Hugo static site generator with the Learn theme.

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd 000009-AWSSupport
   ```

2. **Install Hugo**
   ```bash
   # macOS
   brew install hugo
   
   # Ubuntu/Debian
   sudo apt install hugo
   
   # Windows
   choco install hugo
   ```

3. **Run the development server**
   ```bash
   hugo server -D
   ```

4. **Access the workshop**
   Open http://localhost:1313 in your browser

### Building for Production

```bash
hugo --minify
```

The generated site will be in the `public/` directory.

## 📁 Project Structure

```
000009-AWSSupport/
├── content/                    # Workshop content
│   ├── 1-support-plans/       # Support plans overview
│   ├── 2-access-support/      # Accessing AWS Support
│   └── 3-manage-cases/        # Managing support requests
├── static/                     # Static assets
│   ├── images/                # Workshop images
│   └── css/                   # Custom styles
├── themes/                     # Hugo theme
├── layouts/                    # Custom layouts
├── config.toml                # Hugo configuration
└── public/                    # Generated site (after build)
```

## 🌐 Multi-language Support

This workshop supports both English and Vietnamese:
- **English**: Default language
- **Vietnamese**: Available at `/vi/` path

## 🎨 Customization

### Theme Configuration
The workshop uses the Hugo Learn theme with workshop variant:
```toml
theme = "hugo-theme-learn"
themeVariant = "workshop"
```

### Custom Styling
Custom CSS is located in:
- `static/css/theme-workshop.css`
- `static/css/theme-mine.css`

## 📚 Learning Objectives

By completing this workshop, you will:

1. **Understand AWS Support Plans**
   - Compare features across Basic, Developer, Business, and Enterprise plans
   - Identify the right support plan for different scenarios

2. **Navigate AWS Support**
   - Access the Support Center
   - Understand support request types
   - Change support packages

3. **Manage Support Cases**
   - Create effective support requests
   - Select appropriate severity levels
   - Track and manage ongoing cases

## 🔗 Resources

- [AWS Support Documentation](https://docs.aws.amazon.com/support/)
- [AWS Support Plans](https://aws.amazon.com/support/plans/)
- [AWS Trusted Advisor](https://aws.amazon.com/support/trusted-advisor/)
- [AWS First Cloud Journey](https://cloudjourney.awsstudygroup.com)

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test locally with `hugo server`
5. Submit a pull request

## 📄 License

This project is licensed under the MIT-0 License - see the [LICENSE](LICENSE) file for details.

## 🆘 Support

For questions about this workshop:
- Join the [AWS Study Group Facebook Community](https://www.facebook.com/groups/awsstudygroupfcj)
- Visit the [AWS Study Group Blog](https://aws.amazon.com/blogs)
- Contact: journeyoftheaverageguy@gmail.com

---

**Part of the AWS First Cloud Journey Series**  
Learn more at [cloudjourney.awsstudygroup.com](https://cloudjourney.awsstudygroup.com)

### Update
1. Replace all old images to new images.
2. Change problem from Activation to Question About My Invoice.
3. Make **change-support-package** to Optional.