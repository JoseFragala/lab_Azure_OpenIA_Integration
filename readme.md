# Develop Generative AI Solutions in Azure

The exercises in this repo are designed to provide you with a hands-on learning experience in which you'll explore common tasks that developers perform when building generative AI solutions on Microsoft Azure.

> **Note**: To complete the exercises, you'll need an Azure subscription in which you have sufficient permissions and quota to provision the necessary Azure resources and generative AI models. If you don't already have one, you can sign up for an [Azure account](https://azure.microsoft.com/free). There's a free trial option for new users that includes credits for the first 30 days.

View the exercises in the [GitHub Pages site for this repo](https://go.microsoft.com/fwlink/?linkid=2310724).

> **Note**: While you can complete these exercises on their own, they're designed to complement modules on [Microsoft Learn](https://aka.ms/mslearn-generative-ai), in which you'll find a deeper dive into some of the underlying concepts on which these exercises are based.

## Reporting issues

If you encounter any problems in the exercises, please report them as **issues** in this repo.

## Local configuration

Copy the application's .env.example file to .env in the same folder and fill in your Azure OpenAI endpoint and model deployment name. The .env file is ignored by Git. The chat apps use Azure CLI sign-in via DefaultAzureCredential.

The exercises are based on [Microsoft Learn's mslearn-ai-studio repository](https://github.com/MicrosoftLearning/mslearn-ai-studio).
