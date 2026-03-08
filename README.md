# Chess-Game
#include <SFML/Graphics.hpp>
#include <iostream>
using namespace std;
using namespace sf;
// Score arrays for pawn, knight, bishop, rook, queen
int whitecapturecount[5] = { 0, 0, 0, 0, 0 };
int blackcapturecount[5] = { 0, 0, 0, 0, 0 };
// Board pixel size. We update this when window is resized.
int boardpixel = 640;
//check if a piece string is white
bool iswhitepiece(const string& p)
{
    if (p == "--")
    {
        return false;
    }

    if (p.find("white") != string::npos)
    {
        return true;
    }

    return false;
}

//  function to check if a piece string is black
bool isblackpiece(const string& p)
{
    if (p == "--")
    {
        return false;
    }

    if (p.find("black") != string::npos)
    {
        return true;
    }

    return false;
}

// Pawn move check
bool isLegalPawnMove(string board[8][8], int sr, int sc, int dr, int dc)
{
    string piece = board[sr][sc];
    bool white = iswhitepiece(piece);
    int dir = 0;
    int startrow = 0;

    if (white)
    {
        dir = -1;
        startrow = 6;
    }
    else
    {
        dir = 1;
        startrow = 1;
    }
    // one step forward
    if (dc == sc && dr == sr + dir && board[dr][dc] == "--")
    {
        return true;
    }
    // two steps from starting row
    if (dc == sc && dr == sr + 2 * dir && sr == startrow)
    {
        if (board[sr + dir][sc] == "--" && board[dr][dc] == "--")
        {
            return true;
        }
    }
    // capture diagonally
    if ((dc == sc + 1 || dc == sc - 1) && dr == sr + dir)
    {
        if (board[dr][dc] != "--")
        {
            if (white)
            {
                if (isblackpiece(board[dr][dc]))
                {
                    return true;
                }
            }
            else
            {
                if (iswhitepiece(board[dr][dc]))
                {
                    return true;
                }
            }
        }
    }

    return false;
}
// Rook move check
bool isLegalRookMove(string board[8][8], int sr, int sc, int dr, int dc)
{
    string piece = board[sr][sc];
    bool white = iswhitepiece(piece);

    if (sr != dr && sc != dc)
    {
        return false;
    }

    if (sr == dr)
    {
        int start = sc + 1;
        int end = dc - 1;

        if (sc > dc)
        {
            start = dc + 1;
            end = sc - 1;
        }

        for (int c = start; c <= end; c++)
        {
            if (board[sr][c] != "--")
            {
                return false;
            }
        }
    }
    if (sc == dc)
    {
        int start = sr + 1;
        int end = dr - 1;

        if (sr > dr)
        {
            start = dr + 1;
            end = sr - 1;
        }
        for (int r = start; r <= end; r++)
        {
            if (board[r][sc] != "--")
            {
                return false;
            }
        }
    }
    if (white)
    {
        if (iswhitepiece(board[dr][dc]))
        {
            return false;
        }
    }
    else
    {
        if (isblackpiece(board[dr][dc]))
        {
            return false;
        }
    }

    return true;
}
// Bishop move check
bool isLegalBishopMove(string board[8][8], int sr, int sc, int dr, int dc)
{
    string piece = board[sr][sc];
    bool white = iswhitepiece(piece);
    int rd = dr - sr;
    int cd = dc - sc;
    if (rd < 0)
    {
        rd = -rd;
    }
    if (cd < 0)
    {
        cd = -cd;
    }
    if (rd != cd)
    {
        return false;
    }
    int rstep = 1;
    int cstep = 1;
    if (dr < sr)
    {
        rstep = -1;
    }
    if (dc < sc)
    {
        cstep = -1;
    }
    int r = sr + rstep;
    int c = sc + cstep;
    while (r != dr && c != dc)
    {
        if (board[r][c] != "--")
        {
            return false;
        }
        r += rstep;
        c += cstep;
    }
    if (white)
    {
        if (iswhitepiece(board[dr][dc]))
        {
            return false;
        }
    }
    else
    {
        if (isblackpiece(board[dr][dc]))
        {
            return false;
        }
    }
    return true;
}

// Knight move check
bool isLegalKnightMove(string board[8][8], int sr, int sc, int dr, int dc)
{
    string piece = board[sr][sc];
    bool white = iswhitepiece(piece);
    int rd = dr - sr;
    int cd = dc - sc;
    if (rd < 0)
    {
        rd = -rd;
    }
    if (cd < 0)
    {
        cd = -cd;
    }
    if (!((rd == 2 && cd == 1) || (rd == 1 && cd == 2)))
    {
        return false;
    }
    if (white)
    {
        if (iswhitepiece(board[dr][dc]))
        {
            return false;
        }
    }
    else
    {
        if (isblackpiece(board[dr][dc]))
        {
            return false;
        }
    }

    return true;
}
// King move check
bool isLegalKingMove(string board[8][8], int sr, int sc, int dr, int dc)
{
    string piece = board[sr][sc];
    bool white = iswhitepiece(piece);
    int rd = dr - sr;
    int cd = dc - sc;
    if (rd < 0)
    {
        rd = -rd;
    }
    if (cd < 0)
    {
        cd = -cd;
    }
    if (rd > 1 || cd > 1)
    {
        return false;
    }
    if (white)
    {
        if (iswhitepiece(board[dr][dc]))
        {
            return false;
        }
    }
    else
    {
        if (isblackpiece(board[dr][dc]))
        {
            return false;
        }
    }
    return true;
}
// Queen move check uses rook or bishop rules
bool isLegalQueenMove(string board[8][8], int sr, int sc, int dr, int dc)
{
    if (isLegalRookMove(board, sr, sc, dr, dc))
    {
        return true;
    }
    if (isLegalBishopMove(board, sr, sc, dr, dc))
    {
        return true;
    }
    return false;
}
// Decide by piece type which rule to call
bool isLegalMove(string board[8][8], int sr, int sc, int dr, int dc)
{
    string piece = board[sr][sc];
    if (piece == "--")
    {
        return false;
    }
    if (piece.find("pawn") != string::npos)
    {
        return isLegalPawnMove(board, sr, sc, dr, dc);
    }
    if (piece.find("rook") != string::npos)
    {
        return isLegalRookMove(board, sr, sc, dr, dc);
    }
    if (piece.find("bishop") != string::npos)
    {
        return isLegalBishopMove(board, sr, sc, dr, dc);
    }
    if (piece.find("knight") != string::npos)
    {
        return isLegalKnightMove(board, sr, sc, dr, dc);
    }
    if (piece.find("queen") != string::npos)
    {
        return isLegalQueenMove(board, sr, sc, dr, dc);
    }
    if (piece.find("king") != string::npos)
    {
        return isLegalKingMove(board, sr, sc, dr, dc);
    }
    return false;
}

// Find king and test all enemy moves to see if king is attacked
bool isKingInCheck(string board[8][8], bool whiteTurn)
{
    int kingX = -1;
    int kingY = -1;
    string kingname = "";
    if (whiteTurn)
    {
        kingname = "white king";
    }
    else
    {
        kingname = "black king";
    }
    for (int r = 0; r < 8; r++)
    {
        for (int c = 0; c < 8; c++)
        {
            if (board[r][c] == kingname)
            {
                kingY = r;
                kingX = c;
            }
        }
    }
    for (int r = 0; r < 8; r++)
    {
        for (int c = 0; c < 8; c++)
        {
            if (whiteTurn)
            {
                if (isblackpiece(board[r][c]))
                {
                    if (isLegalMove(board, r, c, kingY, kingX))
                    {
                        return true;
                    }
                }
            }
            else
            {
                if (iswhitepiece(board[r][c]))
                {
                    if (isLegalMove(board, r, c, kingY, kingX))
                    {
                        return true;
                    }
                }
            }
        }
    }
    return false;
}

// Check whether any legal move exists for the player
bool hasAnyLegalMoves(string board[8][8], bool whiteTurn)
{
    for (int sr = 0; sr < 8; sr++)
    {
        for (int sc = 0; sc < 8; sc++)
        {
            if (whiteTurn)
            {
                if (!iswhitepiece(board[sr][sc]))
                {
                    continue;
                }
            }
            else
            {
                if (!isblackpiece(board[sr][sc]))
                {
                    continue;
                }
            }
            for (int dr = 0; dr < 8; dr++)
            {
                for (int dc = 0; dc < 8; dc++)
                {
                    if (isLegalMove(board, sr, sc, dr, dc))
                    {
                        string temp = board[dr][dc];
                        board[dr][dc] = board[sr][sc];
                        board[sr][sc] = "--";

                        if (!isKingInCheck(board, whiteTurn))
                        {
                            board[sr][sc] = board[dr][dc];
                            board[dr][dc] = temp;
                            return true;
                        }
                        board[sr][sc] = board[dr][dc];
                        board[dr][dc] = temp;
                    }
                }
            }
        }
    }
    return false;
}

// Pawn promotion: simple auto queen
void checkPawnPromotion(string board[8][8])
{
    for (int c = 0; c < 8; c++)
    {
        if (board[0][c] == "white pawn")
        {
            board[0][c] = "white queen";
        }
        if (board[7][c] == "black pawn")
        {
            board[7][c] = "black queen";
        }
    }
}

// Update capture counts
void updateCaptureCount(const string& capturedPiece)
{
    if (capturedPiece == "--")
    {
        return;
    }
    int idx = -1;
    if (capturedPiece.find("pawn") != string::npos)
    {
        idx = 0;
    }
    else if (capturedPiece.find("knight") != string::npos)
    {
        idx = 1;
    }
    else if (capturedPiece.find("bishop") != string::npos)
    {
        idx = 2;
    }
    else if (capturedPiece.find("rook") != string::npos)
    {
        idx = 3;
    }
    else if (capturedPiece.find("queen") != string::npos)
    {
        idx = 4;
    }
    else
    {
        return;
    }
    if (iswhitepiece(capturedPiece))
    {
        // black captured white piece
        blackcapturecount[idx] = blackcapturecount[idx] + 1;
    }
    else if (isblackpiece(capturedPiece))
    {
        // white captured black piece
        whitecapturecount[idx] = whitecapturecount[idx] + 1;
    }
}
// Draw small red blocks for count
void drawNumber(RenderWindow& window, int count, float x, float y)
{
    RectangleShape block(Vector2f(12, 12));
    block.setFillColor(Color(200, 30, 30));
    for (int i = 0; i < count; i++)
    {
        block.setPosition(x + i * 14.0f, y);
        window.draw(block);
    }
}
// Draw scoreboard on the right
void drawScoreboard(RenderWindow& window,
    Sprite& wpawnSprite, Sprite& wknightSprite, Sprite& wbishopSprite, Sprite& wrookSprite, Sprite& wqueenSprite,
    Sprite& bpawnSprite, Sprite& bknightSprite, Sprite& bbishopSprite, Sprite& brookSprite, Sprite& bqueenSprite)
{
    // background for scoreboard
    RectangleShape background(Vector2f(300.0f, 600.0f));
    background.setPosition((float)boardpixel + 20.0f, 20.0f);
    background.setFillColor(Color(211, 211, 211));
    window.draw(background);
    float baseX = (float)boardpixel + 40.0f;
    float whiteY = 40.0f;
    float blackY = 340.0f;
    float iconSize = 36.0f;
    const Texture* tex;
    tex = wpawnSprite.getTexture();
    if (tex != NULL)
    {
        Vector2u t = tex->getSize();
        if (t.x != 0 && t.y != 0)
        {
            wpawnSprite.setScale(iconSize / float(t.x), iconSize / float(t.y));
        }
    }
    tex = wknightSprite.getTexture();
    if (tex != NULL)
    {
        Vector2u t = tex->getSize();
        if (t.x != 0 && t.y != 0)
        {
            wknightSprite.setScale(iconSize / float(t.x), iconSize / float(t.y));
        }
    }
    tex = wbishopSprite.getTexture();
    if (tex != NULL)
    {
        Vector2u t = tex->getSize();
        if (t.x != 0 && t.y != 0)
        {
            wbishopSprite.setScale(iconSize / float(t.x), iconSize / float(t.y));
        }
    }

    tex = wrookSprite.getTexture();
    if (tex != NULL)
    {
        Vector2u t = tex->getSize();
        if (t.x != 0 && t.y != 0)
        {
            wrookSprite.setScale(iconSize / float(t.x), iconSize / float(t.y));
        }
    }

    tex = wqueenSprite.getTexture();
    if (tex != NULL)
    {
        Vector2u t = tex->getSize();
        if (t.x != 0 && t.y != 0)
        {
            wqueenSprite.setScale(iconSize / float(t.x), iconSize / float(t.y));
        }
    }

    tex = bpawnSprite.getTexture();
    if (tex != NULL)
    {
        Vector2u t = tex->getSize();
        if (t.x != 0 && t.y != 0)
        {
            bpawnSprite.setScale(iconSize / float(t.x), iconSize / float(t.y));
        }
    }

    tex = bknightSprite.getTexture();
    if (tex != NULL)
    {
        Vector2u t = tex->getSize();
        if (t.x != 0 && t.y != 0)
        {
            bknightSprite.setScale(iconSize / float(t.x), iconSize / float(t.y));
        }
    }

    tex = bbishopSprite.getTexture();
    if (tex != NULL)
    {
        Vector2u t = tex->getSize();
        if (t.x != 0 && t.y != 0)
        {
            bbishopSprite.setScale(iconSize / float(t.x), iconSize / float(t.y));
        }
    }
    tex = brookSprite.getTexture();
    if (tex != NULL)
    {
        Vector2u t = tex->getSize();
        if (t.x != 0 && t.y != 0)
        {
            brookSprite.setScale(iconSize / float(t.x), iconSize / float(t.y));
        }
    }
    tex = bqueenSprite.getTexture();
    if (tex != NULL)
    {
        Vector2u t = tex->getSize();
        if (t.x != 0 && t.y != 0)
        {
            bqueenSprite.setScale(iconSize / float(t.x), iconSize / float(t.y));
        }
    }
    // draw white captures
    wpawnSprite.setPosition(baseX, whiteY);
    window.draw(wpawnSprite);
    drawNumber(window, whitecapturecount[0], baseX + 44.0f, whiteY);

    wknightSprite.setPosition(baseX, whiteY + 50.0f);
    window.draw(wknightSprite);
    drawNumber(window, whitecapturecount[1], baseX + 44.0f, whiteY + 50.0f);

    wbishopSprite.setPosition(baseX, whiteY + 100.0f);
    window.draw(wbishopSprite);
    drawNumber(window, whitecapturecount[2], baseX + 44.0f, whiteY + 100.0f);

    wrookSprite.setPosition(baseX, whiteY + 150.0f);
    window.draw(wrookSprite);
    drawNumber(window, whitecapturecount[3], baseX + 44.0f, whiteY + 150.0f);

    wqueenSprite.setPosition(baseX, whiteY + 200.0f);
    window.draw(wqueenSprite);
    drawNumber(window, whitecapturecount[4], baseX + 44.0f, whiteY + 200.0f);

    // draw black captures
    bpawnSprite.setPosition(baseX, blackY);
    window.draw(bpawnSprite);
    drawNumber(window, blackcapturecount[0], baseX + 44.0f, blackY);

    bknightSprite.setPosition(baseX, blackY + 50.0f);
    window.draw(bknightSprite);
    drawNumber(window, blackcapturecount[1], baseX + 44.0f, blackY + 50.0f);

    bbishopSprite.setPosition(baseX, blackY + 100.0f);
    window.draw(bbishopSprite);
    drawNumber(window, blackcapturecount[2], baseX + 44.0f, blackY + 100.0f);

    brookSprite.setPosition(baseX, blackY + 150.0f);
    window.draw(brookSprite);
    drawNumber(window, blackcapturecount[3], baseX + 44.0f, blackY + 150.0f);

    bqueenSprite.setPosition(baseX, blackY + 200.0f);
    window.draw(bqueenSprite);
    drawNumber(window, blackcapturecount[4], baseX + 44.0f, blackY + 200.0f);
}

// Draw board squares and highlight moves
void drawBoard(RenderWindow& window, RectangleShape& whiteSq, RectangleShape& greenSq,
    RectangleShape& redSq, RectangleShape& hlSq,
    string board[8][8], Vector2i sel)
{
    float boardPx = (float)boardpixel;
    float sw = boardPx / 8.0f;
    float sh = boardPx / 8.0f;
    Font font;
    font.loadFromFile("assets/images/arial.ttf");
    for (int r = 0; r < 8; r++)
    {
        for (int c = 0; c < 8; c++)
        {
            if ((r + c) % 2 == 0)
            {
                whiteSq.setSize(Vector2f(sw, sh));
                whiteSq.setPosition(c * sw, r * sh);
                window.draw(whiteSq);
            }
            else
            {
                greenSq.setSize(Vector2f(sw, sh));
                greenSq.setPosition(c * sw, r * sh);
                window.draw(greenSq);
            }
            if (sel.x == c && sel.y == r)
            {
                hlSq.setSize(Vector2f(sw, sh));
                hlSq.setPosition(c * sw, r * sh);
                window.draw(hlSq);
            }

            if (sel.x != -1 && sel.y != -1)
            {
                if (!(sel.x == c && sel.y == r))
                {
                    if (isLegalMove(board, sel.y, sel.x, r, c))
                    {
                        redSq.setSize(Vector2f(sw, sh));
                        redSq.setPosition(c * sw, r * sh);
                        window.draw(redSq);
                    }
                }
            }
        }
    }
    // . DRAW NUMBERS (8 to 1)
    for (int i = 0; i < 8; i++)
    {
        Text numText;
        numText.setFont(font);
        numText.setString(to_string(8 - i));
        numText.setCharacterSize(20);
        numText.setFillColor(Color::Black);
        numText.setPosition(5, i * sh);
        window.draw(numText);
    }

    // 3. DRAW LETTERS (a to h)
    for (int i = 0; i < 8; i++)
    {
        Text letText;
        letText.setFont(font);
        letText.setString(string(1, 'a' + i));
        letText.setCharacterSize(20);
        letText.setFillColor(Color::Black);
        letText.setPosition(i * sw + 15, boardPx-25);
        window.draw(letText);
    }
}
// Draw pieces on board
void drawPieces(RenderWindow& window, string board[8][8],
    Sprite& brookSprite, Sprite& bknightSprite, Sprite& bbishopSprite, Sprite& bqueenSprite, Sprite& bkingSprite, Sprite& bpawnSprite,
    Sprite& wrookSprite, Sprite& wknightSprite, Sprite& wbishopSprite, Sprite& wqueenSprite, Sprite& wkingSprite, Sprite& wpawnSprite)
{
    float boardPx = (float)boardpixel;
    float sw = boardPx / 8.0f;
    float sh = boardPx / 8.0f;

    for (int r = 0; r < 8; r++)
    {
        for (int c = 0; c < 8; c++)
        {
            string p = board[r][c];
            Sprite* s = NULL;

            if (p == "black rook")
            {
                s = &brookSprite;
            }
            else if (p == "black knight")
            {
                s = &bknightSprite;
            }
            else if (p == "black bishop")
            {
                s = &bbishopSprite;
            }
            else if (p == "black queen")
            {
                s = &bqueenSprite;
            }
            else if (p == "black king")
            {
                s = &bkingSprite;
            }
            else if (p == "black pawn")
            {
                s = &bpawnSprite;
            }
            else if (p == "white rook")
            {
                s = &wrookSprite;
            }
            else if (p == "white knight")
            {
                s = &wknightSprite;
            }
            else if (p == "white bishop")
            {
                s = &wbishopSprite;
            }
            else if (p == "white queen")
            {
                s = &wqueenSprite;
            }
            else if (p == "white king")
            {
                s = &wkingSprite;
            }
            else if (p == "white pawn")
            {
                s = &wpawnSprite;
            }
            if (s != NULL)
            {
                const Texture* tex = s->getTexture();
                if (tex != NULL)
                {
                    Vector2u tsize = tex->getSize();
                    if (tsize.x != 0 && tsize.y != 0)
                    {
                        s->setScale(sw / float(tsize.x), sh / float(tsize.y));
                    }
                }
                s->setPosition(c * sw, r * sh);
                window.draw(*s);
            }
        }
    }
}
// Handle mouse click and other events
void handleEvent(RenderWindow& window, Event& ev, string board[8][8], Vector2i& sel,
    bool& whiteTurn, bool& gameOver, string& endMessage)
{
    if (gameOver)
    {
        return;
    }
    if (ev.type == Event::MouseButtonPressed)
    {
        if (ev.mouseButton.button == Mouse::Left)
        {
            // convert mouse pixel to world coords (this handles resize view)
            Vector2i mousePixel(ev.mouseButton.x, ev.mouseButton.y);
            Vector2f worldPos = window.mapPixelToCoords(mousePixel);
            float boardPx = (float)boardpixel;
            float sw = boardPx / 8.0f;
            float sh = boardPx / 8.0f;
            int c = int(worldPos.x / sw);
            int r = int(worldPos.y / sh);
            if (c < 0)
            {
                c = 0;
            }
            if (c > 7)
            {
                c = 7;
            }
            if (r < 0)
            {
                r = 0;
            }
            if (r > 7)
            {
                r = 7;
            }
            // first click: select piece
            if (sel.x == -1 && sel.y == -1)
            {
                if (board[r][c] != "--")
                {
                    if (whiteTurn)
                    {
                        if (iswhitepiece(board[r][c]))
                        {
                            sel.x = c;
                            sel.y = r;
                            cout << "Selected " << board[r][c] << " at (" << r << "," << c << ")" << endl;
                        }
                    }
                    else
                    {
                        if (isblackpiece(board[r][c]))
                        {
                            sel.x = c;
                            sel.y = r;
                            cout << "Selected " << board[r][c] << " at (" << r << "," << c << ")" << endl;
                        }
                    }
                }
            }
            else
            {
                // cancel selection if same square
                if (sel.x == c && sel.y == r)
                {
                    sel.x = -1;
                    sel.y = -1;
                    return;
                }
                // try move
                if (isLegalMove(board, sel.y, sel.x, r, c))
                {
                    string temp = board[r][c]; // captured piece or "--"
                    board[r][c] = board[sel.y][sel.x];
                    board[sel.y][sel.x] = "--";

                    // check if move leaves own king in check
                    if (isKingInCheck(board, whiteTurn))
                    {
                        cout << "Illegal move! King in check." << endl;
                        board[sel.y][sel.x] = board[r][c];
                        board[r][c] = temp;
                    }
                    else
                    {
                        // move accepted
                        cout << "Moved " << board[r][c] << " to (" << r << "," << c << ")" << endl;

                        // update capture counts
                        updateCaptureCount(temp);

                        // pawn promotion
                        checkPawnPromotion(board);

                        // toggle turn
                        if (whiteTurn)
                        {
                            whiteTurn = false;
                        }
                        else
                        {
                            whiteTurn = true;
                        }
                    }
                    sel.x = -1;
                    sel.y = -1;
                    // check for checkmate or stalemate
                    if (isKingInCheck(board, whiteTurn))
                    {
                        if (!hasAnyLegalMoves(board, whiteTurn))
                        {
                            gameOver = true;
                            if (whiteTurn)
                            {
                                endMessage = "White is checkmated! Black wins!";
                            }
                            else
                            {
                                endMessage = "Black is checkmated! White wins!";
                            }
                            cout << endMessage << endl;
                        }
                    }
                    else
                    {
                        if (!hasAnyLegalMoves(board, whiteTurn))
                        {
                            gameOver = true;
                            endMessage = "Stalemate!";
                            cout << endMessage << endl;
                        }
                    }
                }
                else
                {
                    cout << "Illegal move!" << endl;
                    sel.x = -1;
                    sel.y = -1;
                }
            }
        }
    }
}
int main()
{
    // window starts wide enough for board and scoreboard
    RenderWindow window(VideoMode(1000, 700), "Chess Game", Style::Default);
    window.setFramerateLimit(60);
    // selection and state
    Vector2i sel(-1, -1);
    bool whiteTurn = true;
    bool gameOver = false;
    string endMessage = " ";
    // board setup with lowercase piece names
    string board[8][8] = {
        "black rook","black knight","black bishop","black queen","black king","black bishop","black knight","black rook",
        "black pawn","black pawn","black pawn","black pawn","black pawn","black pawn","black pawn","black pawn",
        "--","--","--","--","--","--","--","--",
        "--","--","--","--","--","--","--","--",
        "--","--","--","--","--","--","--","--",
        "--","--","--","--","--","--","--","--",
        "white pawn","white pawn","white pawn","white pawn","white pawn","white pawn","white pawn","white pawn",
        "white rook","white knight","white bishop","white queen","white king","white bishop","white knight","white rook"
    };
    // textures
    Texture blackRookTexture;
    Texture blackKnightTexture;
    Texture blackBishopTexture;
    Texture blackQueenTexture;
    Texture blackKingTexture;
    Texture blackPawnTexture;

    Texture whiteRookTexture;
    Texture whiteKnightTexture;
    Texture whiteBishopTexture;
    Texture whiteQueenTexture;
    Texture whiteKingTexture;
    Texture whitePawnTexture;

    if (!blackRookTexture.loadFromFile("assets/images/black-rook.png"))
    {
        cout << "err black rook" << endl;
    }
    if (!blackKnightTexture.loadFromFile("assets/images/black-knight.png"))
    {
        cout << "err black knight" << endl;
    }
    if (!blackBishopTexture.loadFromFile("assets/images/black-bishop.png"))
    {
        cout << "err black bishop" << endl;
    }
    if (!blackQueenTexture.loadFromFile("assets/images/black-queen.png"))
    {
        cout << "err black queen" << endl;
    }
    if (!blackKingTexture.loadFromFile("assets/images/black-king.png"))
    {
        cout << "err black king" << endl;
    }
    if (!blackPawnTexture.loadFromFile("assets/images/black-pawn.png"))
    {
        cout << "err black pawn" << endl;
    }
    if (!whiteRookTexture.loadFromFile("assets/images/white-rook.png"))
    {
        cout << "err white rook" << endl;
    }
    if (!whiteKnightTexture.loadFromFile("assets/images/white-knight.png"))
    {
        cout << "err white knight" << endl;
    }
    if (!whiteBishopTexture.loadFromFile("assets/images/white-bishop.png"))
    {
        cout << "err white bishop" << endl;
    }
    if (!whiteQueenTexture.loadFromFile("assets/images/white-queen.png"))
    {
        cout << "err white queen" << endl;
    }
    if (!whiteKingTexture.loadFromFile("assets/images/white-king.png"))
    {
        cout << "err white king" << endl;
    }
    if (!whitePawnTexture.loadFromFile("assets/images/white-pawn.png"))
    {
        cout << "err white pawn" << endl;
    }
    // sprites with simple names
    Sprite brook(blackRookTexture);
    Sprite bknight(blackKnightTexture);
    Sprite bbishop(blackBishopTexture);
    Sprite bqueen(blackQueenTexture);
    Sprite bking(blackKingTexture);
    Sprite bpawn(blackPawnTexture);

    Sprite wrook(whiteRookTexture);
    Sprite wknight(whiteKnightTexture);
    Sprite wbishop(whiteBishopTexture);
    Sprite wqueen(whiteQueenTexture);
    Sprite wking(whiteKingTexture);
    Sprite wpawn(whitePawnTexture);

    // small sprites for scoreboard reuse same sprites
    Sprite wpawnScore = wpawn;
    Sprite wknightScore = wknight;
    Sprite wbishopScore = wbishop;
    Sprite wrookScore = wrook;
    Sprite wqueenScore = wqueen;

    Sprite bpawnScore = bpawn;
    Sprite bknightScore = bknight;
    Sprite bbishopScore = bbishop;
    Sprite brookScore = brook;
    Sprite bqueenScore = bqueen;

    // board square shapes
    RectangleShape whiteSq(Vector2f(80, 80));
    RectangleShape greenSq(Vector2f(80, 80));
    RectangleShape redSq(Vector2f(80, 80));
    RectangleShape hlSq(Vector2f(80, 80));

    whiteSq.setFillColor(Color(240, 217, 181));
    greenSq.setFillColor(Color(118, 150, 86));
    redSq.setFillColor(Color(255, 0, 0, 80));
    hlSq.setFillColor(Color(0, 255, 0, 80));
    // set initial view
    View view(FloatRect(0.0f, 0.0f, 1000.0f, 640.0f));
    window.setView(view);
    // main loop
    while (window.isOpen())
    {
        Event ev;
        while (window.pollEvent(ev))
        {
            if (ev.type == Event::Closed)
            {
                window.close();
            }
            // handle window resize
            if (ev.type == Event::Resized)
            {
                int newW = ev.size.width;
                int newH = ev.size.height;
                // make board square size to smallest of width or height
                int spaceForBoard = min(newW, newH);
                // keep boardPixel not bigger than 640 to keep visuals similar
                if (spaceForBoard > 640)
                {
                    boardpixel = 640;
                }
                else
                {
                    boardpixel = spaceForBoard;
                }
                // set view so coordinates match window pixels for drawing
                FloatRect visibleArea(0.0f, 0.0f, (float)newW, (float)newH);
                window.setView(View(visibleArea));
            }
            // pass event to handler
            handleEvent(window, ev, board, sel, whiteTurn, gameOver, endMessage);
        }
        window.clear(Color::Black);
        // draw board and pieces
        drawBoard(window, whiteSq, greenSq, redSq, hlSq, board, sel);
        drawPieces(window, board, 

            brook, bknight, bbishop, bqueen, bking, bpawn,
            wrook, wknight, wbishop, wqueen, wking, wpawn);
        // draw scoreboard to right of board
        drawScoreboard(window,
            wpawnScore, wknightScore, wbishopScore, wrookScore, wqueenScore,
            bpawnScore, bknightScore, bbishopScore, brookScore, bqueenScore);
        // simple overlay when game over
        if (gameOver)
        {
            RectangleShape overlay(Vector2f((float)boardpixel, (float)boardpixel));
            overlay.setPosition(0.0f, 0.0f);
            overlay.setFillColor(Color(0, 0, 0, 120));
            window.draw(overlay);
        }
        window.display();
    }
    return 0;
}
