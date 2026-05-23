This is the start of your repository for the Advanced Software Engineering course.
1. Clone this repository to your computer.
2. Create a basic project of your chosen application type within a sub-folder of your clone.
3. Establish a proper .gitignore file for your project before making any commits into revision control.
4. Commit the starter files for the basic project.
5. Begin work on your project features.
# my work begins now
' my math game below
#
Partial Public Class Form1

    ' Create a Random object called randomizer to generate random numbers.
    Private randomizer As New System.Random()

    ' These integer variables store the numbers for the addition problem.
    Private addend1 As Integer
    Private addend2 As Integer

    ' These integer variables store the numbers for the subtraction problem.
    Private minuend As Integer
    Private subtrahend As Integer

    ' These integer variables store the numbers for the multiplication problem.
    Private multiplicand As Integer
    Private multiplier As Integer

    ' These integer variables store the numbers for the division problem.
    Private dividend As Integer
    Private divisor As Integer
    ' This integer variable keeps track of the 
    ' remaining time.
    Private timeLeft As Integer

    Private Sub Label1_Click(sender As Object, e As EventArgs) Handles Label1.Click

    End Sub

    Private Sub plusLeftLabel_Click(sender As Object, e As EventArgs) Handles plusLeftLabel.Click

    End Sub

    Private Sub plusRightLabel_Click(sender As Object, e As EventArgs) Handles plusRightLabel.Click

    End Sub

    ''' <summary>
    ''' Check the answers to see if the user got everything right.
    ''' </summary>
    ''' <returns>True if the answer's correct, false otherwise.</returns>
    ''' <remarks></remarks>
    Public Function CheckTheAnswer() As Boolean

        If addend1 + addend2 = sum.Value AndAlso
       minuend - subtrahend = difference.Value AndAlso
       multiplicand * multiplier = product.Value AndAlso
       dividend / divisor = quotient.Value Then

            Return True
        Else
            Return False
        End If

    End Function
    Private Sub Timer1_Tick(sender As Object, e As EventArgs) Handles Timer1.Tick

        If CheckTheAnswer() Then
            ' If CheckTheAnswer() returns true, then the user 
            ' got the answer right. Stop the timer  
            ' and show a MessageBox.
            Timer1.Stop()
            MessageBox.Show("You got all of the answers right!", "Congratulations!")
            startButton.Enabled = True
        ElseIf timeLeft > 0 Then
            ' If CheckTheAnswer() returns false, keep counting
            ' down. Decrease the time left by one second and 
            ' display the new time left by updating the 
            ' Time Left label.
            timeLeft -= 1
            timeLabel.Text = timeLeft & " seconds"
        Else
            ' If the user ran out of time, stop the timer, show
            ' a MessageBox, and fill in the answers.
            Timer1.Stop()
            timeLabel.Text = "Time's up!"
            MessageBox.Show("You didn't finish in time.", "Sorry!")
            sum.Value = addend1 + addend2
            difference.Value = minuend - subtrahend
            product.Value = multiplicand * multiplier
            quotient.Value = dividend / divisor
            startButton.Enabled = True
        End If

    End Sub
    Public Sub StartTheQuiz()
        ' Fill in the addition problem.
        addend1 = randomizer.Next(51)
        addend2 = randomizer.Next(51)

        plusLeftLabel.Text = addend1.ToString()
        plusRightLabel.Text = addend2.ToString()
        sum.Value = 0

        ' Fill in the subtraction problem.
        minuend = randomizer.Next(1, 101)
        subtrahend = randomizer.Next(1, minuend)
        minusLeftLabel.Text = minuend.ToString()
        minusRightLabel.Text = subtrahend.ToString()
        difference.Value = 0

        ' Fill in the multiplication problem.
        multiplicand = randomizer.Next(2, 11)
        multiplier = randomizer.Next(2, 11)
        timesLeftLabel.Text = multiplicand.ToString()
        timesRightLabel.Text = multiplier.ToString()
        product.Value = 0

        ' Fill in the division problem.
        divisor = randomizer.Next(2, 11)
        Dim temporaryQuotient As Integer = randomizer.Next(2, 11)
        dividend = divisor * temporaryQuotient
        dividedLeftLabel.Text = dividend.ToString()
        dividedRightLabel.Text = divisor.ToString()
        quotient.Value = 0
    End Sub

    ' Call the StartTheQuiz() method when the Start button is clicked
    Private Sub startButton_Click(sender As Object, e As EventArgs)
        StartTheQuiz()
        startButton.Enabled = False
    End Sub
    ' Register handlers at runtime to avoid Edit-and-Continue restart requirement
    Public Sub New()
        InitializeComponent()
        AddHandler Me.Load, AddressOf Form1_Load
    End Sub

    Private Sub Form1_Load(sender As Object, e As EventArgs)
        AddHandler startButton.Click, AddressOf startButton_Click
End Sub

End Class
