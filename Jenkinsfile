pipeline{
agent any
tools{
jdk 'JDK'
}
stages{
stage('Checkout'){
steps{
git branch:'master',url:'https://github.com/sumanthr27/GradleIA.git'
}
}
stage('Build')
{
steps{
sh './gradlew build'
}
}
stage('Test')
{
steps{
sh './gradlew test'
}
}
stage('Run')
{
steps{
sh './gradlew run'
}
}
}
post{
success{
echo 'Build Success'
}
failure{
echo 'Build fail'
}
}
}
